# Full-stack-task-and-habit-tracker-
Starting a project overview on a full stack habit and task tracker 
#text
task-habit-tracker/
  backend/
    src/
      index.js
      config/
        db.js
      middleware/
        auth.js
      models/
        user.js
        task.js
        habit.js
      routes/
        auth.js
        tasks.js
        habits.js
      controllers/
        authController.js
        taskController.js
        habitController.js
    package.json
    .env.example
  frontend/
    src/
      components/
      pages/
      api/
      App.jsx
      main.jsx
    package.json
  README.md
#bash
npm init -y
npm install express pg bcrypt jsonwebtoken dotenv cors
npm install --save-dev nodemon
#json
"scripts": {
  "dev": "nodemon src/index.js",
  "start": "node src/index.js"
}
#.env example
PORT=4000
DATABASE_URL=postgresql://user:password@localhost:5432/task_habit_tracker
JWT_SECRET=super_secret_key
JWT_EXPIRES_IN=7d
#sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  due_date DATE,
  tag TEXT,          -- e.g. 'Work', 'Study', 'Health'
  is_completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE habits (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  tag TEXT,
  frequency TEXT DEFAULT 'daily', -- daily, weekly, etc.
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE habit_completions (
  id SERIAL PRIMARY KEY,
  habit_id INTEGER REFERENCES habits(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  date DATE NOT NULL
);
#src/index.js
import express from 'express';
import dotenv from 'dotenv';
import cors from 'cors';
import authRoutes from './routes/auth.js';
import taskRoutes from './routes/tasks.js';
import habitRoutes from './routes/habits.js';

dotenv.config();

const app = express();
app.use(express.json());
app.use(cors({
  origin: 'http://localhost:5173',
  credentials: true
}));

app.use('/api/auth', authRoutes);
app.use('/api/tasks', taskRoutes);
app.use('/api/habits', habitRoutes);

const port = process.env.PORT || 4000;
app.listen(port, () => {
  console.log(`API running on http://localhost:${port}`);
});
# db config
import pkg from 'pg';
import dotenv from 'dotenv';

dotenv.config();
const { Pool } = pkg;

export const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});
#src/middleware/auth.js
import jwt from 'jsonwebtoken';

export function authRequired(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ message: 'Missing token' });
  }

  const token = authHeader.split(' ')[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    req.user = { id: payload.sub };
    next();
  } catch (err) {
    return res.status(401).json({ message: 'Invalid token' });
  }
}
#Auth routes
import express from 'express';
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';
import { pool } from '../config/db.js';

const router = express.Router();

// POST /api/auth/register
router.post('/register', async (req, res) => {
  const { email, password } = req.body;
  try {
    const existing = await pool.query('SELECT id FROM users WHERE email=$1', [email]);
    if (existing.rows.length) {
      return res.status(400).json({ message: 'Email already in use' });
    }
    const hash = await bcrypt.hash(password, 10);
    const result = await pool.query(
      'INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id, email',
      [email, hash]
    );
    const user = result.rows[0];
    const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET, {
      expiresIn: process.env.JWT_EXPIRES_IN || '7d',
    });
    res.status(201).json({ user, token });
  } catch (err) {
    res.status(500).json({ message: 'Server error' });
  }
});

// POST /api/auth/login
router.post('/login', async (req, res) => {
  const { email, password } = req.body;
  try {
    const result = await pool.query('SELECT * FROM users WHERE email=$1', [email]);
    const user = result.rows[0];
    if (!user) return res.status(400).json({ message: 'Invalid credentials' });

    const match = await bcrypt.compare(password, user.password_hash);
    if (!match) return res.status(400).json({ message: 'Invalid credentials' });

    const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET, {
      expiresIn: process.env.JWT_EXPIRES_IN || '7d',
    });
    res.json({ user: { id: user.id, email: user.email }, token });
  } catch (err) {
    res.status(500).json({ message: 'Server error' });
  }
});

export default router;
# Task routes
import express from 'express';
import { authRequired } from '../middleware/auth.js';
import { pool } from '../config/db.js';

const router = express.Router();
router.use(authRequired);

// Create task
router.post('/', async (req, res) => {
  const { title, description, due_date, tag } = req.body;
  const userId = req.user.id;
  try {
    const result = await pool.query(
      `INSERT INTO tasks (user_id, title, description, due_date, tag)
       VALUES ($1, $2, $3, $4, $5)
       RETURNING *`,
      [userId, title, description, due_date, tag]
    );
    res.status(201).json(result.rows[0]);
  } catch {
    res.status(500).json({ message: 'Server error' });
  }
});

// Get all tasks for user
router.get('/', async (req, res) => {
  const userId = req.user.id;
  try {
    const result = await pool.query(
      'SELECT * FROM tasks WHERE user_id=$1 ORDER BY due_date NULLS LAST, created_at DESC',
      [userId]
    );
    res.json(result.rows);
  } catch {
    res.status(500).json({ message: 'Server error' });
  }
});

// Update task
router.put('/:id', async (req, res) => {
  const userId = req.user.id;
  const { id } = req.params;
  const { title, description, due_date, tag, is_completed } = req.body;
  try {
    const result = await pool.query(
      `UPDATE tasks
       SET title=$1, description=$2, due_date=$3, tag=$4, is_completed=$5
       WHERE id=$6 AND user_id=$7
       RETURNING *`,
      [title, description, due_date, tag, is_completed, id, userId]
    );
    if (!result.rows.length) return res.status(404).json({ message: 'Not found' });
    res.json(result.rows[0]);
  } catch {
    res.status(500).json({ message: 'Server error' });
  }
});

// Delete task
router.delete('/:id', async (req, res) => {
  const userId = req.user.id;
  const { id } = req.params;
  try {
    await pool.query('DELETE FROM tasks WHERE id=$1 AND user_id=$2', [id, userId]);
    res.status(204).end();
  } catch {
    res.status(500).json({ message: 'Server error' });
  }
});

export default router;

#Front end (React)
#bash
npm create vite@latest . -- --template react
npm install
npm install axios
#Api helper
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:4000/api',
});

export function setAuthToken(token) {
  if (token) {
    api.defaults.headers.common['Authorization'] = `Bearer ${token}`;
  } else {
    delete api.defaults.headers.common['Authorization'];
  }
}

export default api;
# pseudo skeleton
import { useEffect, useState } from 'react';
import api, { setAuthToken } from './api/client';
import LoginForm from './components/LoginForm';
import Dashboard from './pages/Dashboard';

function App() {
  const [token, setToken] = useState(localStorage.getItem('token') || '');

  useEffect(() => {
    setAuthToken(token);
    if (token) localStorage.setItem('token', token);
    else localStorage.removeItem('token');
  }, [token]);

  if (!token) {
    return <LoginForm onAuth={(t) => setToken(t)} />;
  }

  return <Dashboard onLogout={() => setToken('')} />;
}

export default App;

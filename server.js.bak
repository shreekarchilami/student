// server.js
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const bcrypt = require('bcrypt');

const User = require('./models/User');
const Course = require('./models/Course');

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.static(__dirname)); // serve your static frontend files

const MONGODB_URI = process.env.MONGODB_URI;
const PORT = process.env.PORT || 3000;

if (!MONGODB_URI) {
  console.error('MONGODB_URI not set in .env');
  process.exit(1);
}

mongoose.connect(MONGODB_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => console.log('✅ Connected to MongoDB Atlas'))
  .catch(err => { console.error('Mongo connect err', err); process.exit(1); });

/*
  ROUTES:
  POST /api/signup      {name, email, password}
  POST /api/login       {email, password}
  GET  /api/courses
  POST /api/courses     {code, name}          (create custom course)
  GET  /api/registrations/:email
  POST /api/registrations/:email/register  {courseId}
  POST /api/registrations/:email/drop      {courseId}
*/

// --- Signup
app.post('/api/signup', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    if (!name || !email || !password) return res.status(400).json({ error: 'Missing fields' });

    const exist = await User.findOne({ email: email.toLowerCase() });
    if (exist) return res.status(409).json({ error: 'Email exists' });

    const hashed = await bcrypt.hash(password, 10);
    const u = new User({ name, email: email.toLowerCase(), password: hashed, registrations: [] });
    await u.save();
    return res.status(201).json({ message: 'Created', email: u.email, name: u.name });
  } catch (e) {
    console.error(e);
    return res.status(500).json({ error: 'Server error' });
  }
});

// --- Login
app.post('/api/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    if (!email || !password) return res.status(400).json({ error: 'Missing fields' });

    const user = await User.findOne({ email: email.toLowerCase() });
    if (!user) return res.status(401).json({ error: 'No account' });

    const ok = await bcrypt.compare(password, user.password);
    if (!ok) return res.status(401).json({ error: 'Invalid password' });

    // return user basic info (no password)
    return res.json({ email: user.email, name: user.name });
  } catch (e) {
    console.error(e);
    return res.status(500).json({ error: 'Server error' });
  }
});

// --- Ensure default courses exist (seed if empty)
async function ensureCourses() {
  const count = await Course.countDocuments();
  if (count === 0) {
    const defaultCourses = [
      { cid: 'c1', code: 'CS101', name: 'Intro to Computer Science' },
      { cid: 'c2', code: 'MATH101', name: 'Calculus I' },
      { cid: 'c3', code: 'ENG201', name: 'Academic Writing' },
      { cid: 'c4', code: 'PHY101', name: 'Physics I' },
      { cid: 'c5', code: 'HIST100', name: 'World History' }
    ];
    await Course.insertMany(defaultCourses);
    console.log('Seeded default courses');
  }
}
ensureCourses().catch(console.error);

// --- List courses
app.get('/api/courses', async (req, res) => {
  try {
    const courses = await Course.find().sort({ code: 1 });
    res.json(courses);
  } catch (e) {
    res.status(500).json({ error: 'Server error' });
  }
});

// --- Add custom course and optionally register the creator
app.post('/api/courses', async (req, res) => {
  try {
    const { code, name, userEmailToRegister } = req.body;
    if (!code || !name) return res.status(400).json({ error: 'Missing fields' });
    const cid = 'c' + Date.now(); // simple id
    const c = new Course({ cid, code: code.toUpperCase().trim(), name });
    await c.save();

    // if userEmailToRegister provided, register them
    if (userEmailToRegister) {
      const user = await User.findOne({ email: userEmailToRegister.toLowerCase() });
      if (user) {
        user.registrations = user.registrations || [];
        if (!user.registrations.includes(cid)) {
          user.registrations.push(cid);
          await user.save();
        }
      }
    }

    res.status(201).json(c);
  } catch (e) {
    console.error(e);
    res.status(500).json({ error: 'Server error' });
  }
});

// --- Get registrations for a user
app.get('/api/registrations/:email', async (req, res) => {
  try {
    const email = req.params.email.toLowerCase();
    const user = await User.findOne({ email });
    if (!user) return res.status(404).json({ registrations: [] });
    return res.json({ registrations: user.registrations || [] });
  } catch (e) {
    res.status(500).json({ error: 'Server error' });
  }
});

// --- Register for a course (adds courseId to user's registrations)
app.post('/api/registrations/:email/register', async (req, res) => {
  try {
    const email = req.params.email.toLowerCase();
    const { courseId } = req.body;
    if (!courseId) return res.status(400).json({ error: 'Missing courseId' });

    const user = await User.findOne({ email });
    if (!user) return res.status(404).json({ error: 'User not found' });

    user.registrations = user.registrations || [];
    if (!user.registrations.includes(courseId)) {
      user.registrations.push(courseId);
      await user.save();
    }
    return res.json({ registrations: user.registrations });
  } catch (e) {
    console.error(e);
    res.status(500).json({ error: 'Server error' });
  }
});

// --- Drop a course
app.post('/api/registrations/:email/drop', async (req, res) => {
  try {
    const email = req.params.email.toLowerCase();
    const { courseId } = req.body;
    if (!courseId) return res.status(400).json({ error: 'Missing courseId' });

    const user = await User.findOne({ email });
    if (!user) return res.status(404).json({ error: 'User not found' });

    user.registrations = (user.registrations || []).filter(id => id !== courseId);
    await user.save();
    return res.json({ registrations: user.registrations });
  } catch (e) {
    console.error(e);
    res.status(500).json({ error: 'Server error' });
  }
});

// fallback serve index.html (SPA-like)
app.get('*', (req, res) => {
  res.sendFile(require('path').join(__dirname, 'index.html'));
});

app.listen(PORT, () => console.log(`🚀 Server running on port ${PORT}`));
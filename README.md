# 🧭 Task Tracker with Smart Insights

A simple full-stack web app built with **Node.js**, **Express**, **SQLite**, and **React (CRA)**.

You can add, update, view, and filter tasks.  
It also shows a small summary about how busy your week looks.

---

## 🚀 Features

- Add new tasks (title, description, priority, due date, status)
- Update or mark tasks as completed
- See a small insight summary (like “Most tasks are high priority”)

---

## ⚙️ Backend Setup

### 1. Go to backend folder
```bash
cd backend

2. Install dependencies
npm install

3. Run the backend
node server.js


The server runs on:
👉 https://thworks-backend-z7b3.onrender.com

4. Files

server.js — Express server with CRUD and insights routes

db.js — SQLite database connection and table setup

🔗 API Endpoints
Method	Endpoint	Description
POST	/tasks	Add a new task
GET	/tasks	Get all tasks (can filter by status or priority)
PATCH	/tasks/:id	Update a task (status or priority)
GET	/insights	Get summary info about tasks
🖥 Frontend Setup (React CRA)
1. Go to frontend folder
cd frontend

2. Install dependencies
npm install

3. Start the frontend
npm start


The app runs on:
👉 http://localhost:3000

Make sure the backend (https://thworks-backend-z7b3.onrender.com) is running too.

🧠 How It Works

The backend stores tasks in an SQLite database.

Each task has:
id, title, description, priority, due_date, status, and created_at.

The frontend calls backend APIs using Axios to show and manage tasks.

The /insights API returns a small text summary about tasks.

🧾 Folder Structure
task-tracker/
├── backend/
│   ├── server.js
│   ├── db.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── DECLARATION.md
├── notes.md
└── README.md

🧩 To Run the App

Open two terminals:

# Terminal 1 - Backend
cd backend
node server.js

# Terminal 2 - Frontend
cd frontend
npm start


# Live Link
👉 https://t-hworks-frontend.vercel.app/
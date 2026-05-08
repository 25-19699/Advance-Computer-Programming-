# Student Record System

**BSIT-1C · John Harriette A. Macalintal**

A full-stack Student Record System with a Python Flask REST API backend and a responsive HTML/CSS/JS frontend.

---

## Setup & Run

### 1. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 2. Start the Flask backend

```bash
python app.py
```

The API runs on `http://localhost:5000`.

### 3. Open the frontend

Open `index.html` in your browser (double-click, or use a local server like Live Server in VS Code).

---

## Features

| Feature | Description |
|---|---|
| **Add Student** | Register students with Name, SR-Code, and Program |
| **Add Course** | Assign courses and grades by SR-Code or name |
| **Student List** | View, search, edit, and delete all students |
| **Student Record** | View full academic record with grade averages |
| **Dashboard** | Quick stats and recent student overview |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | List all students |
| POST | `/api/students` | Add a student |
| GET | `/api/students/<sr_code>` | Get one student |
| PUT | `/api/students/<sr_code>` | Edit student |
| DELETE | `/api/students/<sr_code>` | Delete student |
| POST | `/api/students/<sr_code>/courses` | Save courses |

Data is stored in `students.json` (auto-created on first use).

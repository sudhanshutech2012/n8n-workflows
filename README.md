# 🧠 Health Chatbot (Telegram + n8n)

A simple Telegram-based health chatbot that allows users to log meals, track their daily activity, and manage entries using CRUD operations (Create, Read, Update, Delete).

---

# 🚀 Setup Instructions (Run Locally)

### 1. Install n8n

```bash
npm install n8n -g
```

### 2. Start n8n

```bash
n8n
```

Open in browser:

```
http://localhost:5678
```

---

### 3. Import Workflow

* Open n8n
* Click **Import**
* Paste provided workflow JSON

---

### 4. Setup Telegram Bot

* Open Telegram
* Search for BotFather
* Create a new bot
* Copy the **Bot Token**

---

### 5. Connect Google Sheets

* Create a Google Sheet with columns:

```
id | user_id | date | meal_type | meal_text
```

* Connect Google Sheets node in n8n using OAuth

---

### 6. Activate Workflow

* Click **Activate**
* Send message to bot (e.g., `/log breakfast oats`)

---

# 🔐 Environment Variables

| Variable                  | Description                  |
| ------------------------- | ---------------------------- |
| TELEGRAM_BOT_TOKEN        | Token from BotFather         |
| GOOGLE_SHEETS_CREDENTIALS | OAuth credentials for Sheets |
| N8N_PORT                  | Default: 5678                |

---

# 🧩 Architecture Overview

```
Telegram → n8n Trigger → Command Router (Switch Node)
        → Google Sheets (Database)
        → Telegram Response
```

The system uses a command-based routing approach where each user input is parsed and directed to a specific workflow branch.

---

# 🛠️ Tools & Services Used

### 1. n8n

Workflow automation tool used to build the entire chatbot logic without heavy backend coding.

### 2. Telegram Bot API

Used as the user interface for interacting with the chatbot in real time.

### 3. Google Sheets

Acts as a lightweight database to store and manage user meal logs.

---

# ⚖️ Assumptions & Trade-offs

* Used Google Sheets instead of a database for simplicity and faster setup.
* Command-based input instead of NLP to ensure reliability.
* No authentication layer (user_id from Telegram used as identifier).
* Limited error handling to keep workflow lightweight.

---

# ⏱️ Time Breakdown

| Task                      | Time Spent |
| ------------------------- | ---------- |
| Setup (n8n + Telegram)    | 1 hour     |
| Workflow Design           | 2 hours    |
| Google Sheets Integration | 1 hour     |
| Command Handling Logic    | 2 hours    |
| Testing & Debugging       | 2 hours    |
| Documentation             | 1 hour     |

**Total: ~9 hours**

---

# 🎯 Features

* Log meals (`/log`)
* View meals (`/view`)
* Edit meals (`/edit`)
* Delete meals (`/delete`)
* Simple and scalable workflow design

---

# 📌 Example Commands

```
/log breakfast oats banana
/view
/edit 2 paneer roti
/delete 2
```

---

# 🚀 Future Improvements

* Add NLP-based input parsing
* Replace Google Sheets with a database (PostgreSQL)
* Add calorie tracking and analytics
* Add user authentication and profiles

---

# 👨‍💻 Author

Built as part of an AI Automation / n8n assignment project.

# 🤖 NeuralChat — AI Chatbot Web Application
### College Final Year Project

A full-stack AI chatbot web application built with **Node.js**, **Express**, **MongoDB**, and **Google Gemini AI**.

---

## 📁 Project Folder Structure

```
ai-chatbot-app/
│
├── backend/                        # All server-side code
│   ├── config/
│   │   └── gemini.js               # Google Gemini AI integration
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT authentication middleware
│   ├── models/
│   │   ├── User.js                 # MongoDB User schema
│   │   └── Conversation.js         # MongoDB Chat/Conversation schema
│   ├── routes/
│   │   ├── authRoutes.js           # Register & Login routes
│   │   └── chatRoutes.js           # Chat API routes
│   └── server.js                   # Main Express server
│
├── frontend/                       # All client-side code
│   ├── css/
│   │   ├── auth.css                # Login & Register page styles
│   │   └── chat.css                # Chat page styles
│   ├── js/
│   │   ├── auth.js                 # Shared auth utilities
│   │   └── chat.js                 # Chat page logic
│   └── pages/
│       ├── login.html              # Login page
│       ├── register.html           # Registration page
│       └── chat.html               # Main chat interface
│
├── .env.example                    # Sample environment variables
├── .gitignore                      # Files to exclude from Git
├── package.json                    # Project dependencies
└── README.md                       # This file
```

---

## 🔧 Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Frontend    | HTML5, CSS3, Vanilla JavaScript     |
| Backend     | Node.js, Express.js                 |
| Database    | MongoDB + Mongoose ODM              |
| AI Service  | Google Gemini 1.5 Flash API         |
| Auth        | JWT (JSON Web Tokens) + bcryptjs    |

---

## ✅ Features

- 👤 User Registration with password hashing (bcrypt)
- 🔐 Secure Login with JWT authentication
- 💬 Real-time Chat interface
- 🤖 AI responses via Google Gemini
- 📜 Persistent chat history stored in MongoDB
- 🗂️ Multiple conversations with sidebar history
- 📱 Responsive design (works on mobile)
- 🔒 Protected routes (unauthorized users redirected to login)
- 🚪 Logout functionality

---

## 🚀 Step-by-Step Setup Guide

### Prerequisites
Make sure you have installed:
- [Node.js](https://nodejs.org) (v18 or higher) — `node --version`
- [MongoDB](https://www.mongodb.com/try/download/community) (Community Edition)
- A Google Gemini API key (free)

---

### Step 1 — Download the project
If you downloaded as a ZIP, extract it. Or if using Git:
```bash
git clone <your-repo-url>
cd ai-chatbot-app
```

---

### Step 2 — Install dependencies
```bash
npm install
```
This installs: express, mongoose, bcryptjs, jsonwebtoken, dotenv, cors, @google/generative-ai, nodemon.

---

### Step 3 — Get your Google Gemini API key (FREE)

1. Go to [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Copy the key — you'll need it in the next step

---

### Step 4 — Configure environment variables

Copy the example env file and fill in your values:
```bash
# On Windows:
copy .env.example .env

# On Mac/Linux:
cp .env.example .env
```

Now open `.env` and edit it:
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/neuralchat
JWT_SECRET=pick_any_long_random_string_here_abc123xyz
JWT_EXPIRES_IN=7d
GEMINI_API_KEY=paste_your_gemini_key_here
```

> ⚠️ **Important:** Never share your `.env` file or commit it to GitHub.

---

### Step 5 — Start MongoDB

**On Windows:**
```
Open "Services" → Find "MongoDB" → Start
```
Or via command prompt:
```bash
net start MongoDB
```

**On Mac:**
```bash
brew services start mongodb-community
```

**On Linux (Ubuntu):**
```bash
sudo systemctl start mongod
```

Verify MongoDB is running:
```bash
mongosh
# You should see a MongoDB shell prompt
```

---

### Step 6 — Start the server

**Development mode (auto-restarts on file change):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

You should see:
```
✅  MongoDB connected successfully
🚀  NeuralChat server running at http://localhost:5000
```

---

### Step 7 — Open the application

Open your browser and go to:
```
http://localhost:5000
```

You'll be redirected to the Login page.

1. Click **"Create one"** to register a new account
2. Fill in your name, email, and password
3. Click **"Create Account"** → you'll be redirected to Login
4. Log in with your credentials
5. Start chatting with the AI! 🎉

---

## 🌐 API Endpoints Reference

### Authentication
| Method | Endpoint             | Description        | Auth Required |
|--------|----------------------|--------------------|---------------|
| POST   | /api/auth/register   | Create new account | No            |
| POST   | /api/auth/login      | Login user         | No            |

#### Register Body:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login Body:
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5...",
  "user": { "id": "...", "name": "John Doe", "email": "john@example.com" }
}
```

---

### Chat
| Method | Endpoint               | Description               | Auth Required |
|--------|------------------------|---------------------------|---------------|
| POST   | /api/chat              | Send message, get AI reply | Yes (Bearer)  |
| GET    | /api/chat/history      | List all conversations     | Yes           |
| GET    | /api/chat/history/:id  | Get messages in one chat   | Yes           |
| DELETE | /api/chat/history/:id  | Delete a conversation      | Yes           |

#### Chat Body:
```json
{
  "message": "What is machine learning?",
  "conversationId": "optional_existing_id"
}
```

---

## 🗄️ MongoDB Collections

### users
```js
{
  _id:       ObjectId,
  name:      String,
  email:     String (unique),
  password:  String (hashed with bcrypt),
  createdAt: Date,
  updatedAt: Date
}
```

### conversations
```js
{
  _id:      ObjectId,
  userId:   ObjectId (ref: User),
  preview:  String,
  messages: [
    {
      role:      "user" | "ai",
      content:   String,
      timestamp: Date
    }
  ],
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| `MongoDB connection error` | Make sure MongoDB service is running |
| `Cannot find module` | Run `npm install` again |
| AI returns "API_KEY error" | Check your GEMINI_API_KEY in `.env` |
| Page shows "Not authorized" | Clear localStorage and login again |
| Port 5000 already in use | Change `PORT=5001` in `.env` |

---

## 📸 Pages Overview

- **`/pages/login.html`** — Email + Password login with JWT
- **`/pages/register.html`** — Name + Email + Password signup with strength meter
- **`/pages/chat.html`** — Full chat interface with sidebar history

---

## 🔒 Security Features

- Passwords hashed with **bcrypt** (salt rounds: 12)
- JWT tokens expire after **7 days**
- Protected routes with middleware
- User can only access their own conversations
- HTML escaped in message rendering (XSS prevention)

---

*Built for college final year project — Node.js + Express + MongoDB + Google Gemini AI*

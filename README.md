# 🤖 NeuralChat — AI Chatbot Web Application

🚀 A full-stack AI chatbot web application built using **Node.js, Express.js, MongoDB, and Ollama (LLaMA models)**.
This application enables users to interact with an intelligent chatbot in real time with secure authentication and persistent chat history.

---

## 📌 Features

* 🔐 User Authentication (JWT + bcrypt)
* 💬 Real-time Chat Interface
* 🧠 AI Responses using **Ollama + LLaMA (Local AI Model)**
* 📜 Chat History Storage (MongoDB)
* 🗂️ Multiple Conversations Support
* 📱 Responsive UI
* 🔒 Protected Routes & Secure API

---

## 🏗️ Tech Stack

| Layer    | Technology            |
| -------- | --------------------- |
| Frontend | HTML, CSS, JavaScript |
| Backend  | Node.js, Express.js   |
| Database | MongoDB + Mongoose    |
| AI Model | Ollama (LLaMA)        |
| Auth     | JWT + bcrypt          |

---

## 📁 Project Structure

```
ai-chatbot-app/
│
├── backend/
│   ├── config/
│   │   └── ollama.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   └── Conversation.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── chatRoutes.js
│   └── server.js
│
├── frontend/
│   ├── css/
│   ├── js/
│   └── pages/
│
├── .env
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/neuralchat-ai-chatbot.git
cd neuralchat-ai-chatbot
```

---

### 2️⃣ Install Dependencies

```bash
npm install
```

---

### 3️⃣ Setup Environment Variables

Create `.env` file:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/neuralchat
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=7d
```

---

### 4️⃣ Install & Run Ollama

Download Ollama:
👉 https://ollama.com/

Run LLaMA model:

```bash
ollama run llama3
```

---

### 5️⃣ Start Server

```bash
npm run dev
```

---

### 6️⃣ Open Application

```
http://localhost:5000
```

---

## 🔗 API Endpoints

### Auth

* POST `/api/auth/register`
* POST `/api/auth/login`

### Chat

* POST `/api/chat`
* GET `/api/chat/history`
* DELETE `/api/chat/history/:id`

---

## 🔒 Security Features

* Password hashing using bcrypt
* JWT-based authentication
* Protected API routes
* Secure environment variables

---

## 📸 Screenshots

* Login Page
* Register Page
* Chat Interface
* Chat History

---

## 🚀 Future Improvements

* 🎤 Voice Chat Support
* 🌍 Multi-language Support
* ☁️ Cloud Deployment
* ⚡ Streaming AI Responses
* 🎨 React-based UI

---

## 👩‍💻 Author

**Harshita Sharma**
MCA Student

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

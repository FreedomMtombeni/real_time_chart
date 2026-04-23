# NexChat 💬

A real-time chat application built with **Node.js**, **Socket.IO**, **Tailwind CSS**, and vanilla JavaScript. Multiple users can join a shared room and exchange messages instantly in their browser.

![Node.js](https://img.shields.io/badge/Node.js-v24+-339933?style=flat&logo=node.js&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.x-010101?style=flat&logo=socket.io)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CDN-38BDF8?style=flat&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

---

## ✨ Features

- Real-time messaging between multiple users
- Join prompt — users enter a name before chatting
- Animated ray lights background with neon glow effects
- Gradient message bubbles — outgoing and incoming styled differently
- Sender name and timestamp on every message
- System notifications when users join or leave
- Live connection status indicator
- Fully responsive layout

---

## 📁 Project Structure

```
nexchat/
├── server.js       # Node.js + Socket.IO backend
├── index.html      # Main chat UI
├── style.css       # Custom styles + ray light animations
├── script.js       # Client-side Socket.IO logic
└── package.json    # Project metadata and dependencies
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v14 or higher
- A modern browser (Chrome, Firefox, Edge)
- [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) VS Code extension (to serve the frontend)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/FreedomMtombeni/nexchat.git
cd nexchat
```

**2. Install dependencies**

```bash
npm install
```

**3. Start the server**

```bash
node server.js
```

The server starts silently on port 3001. Leave this terminal open.

**4. Open the frontend**

In VS Code, right-click `index.html` and select **Open with Live Server**.

It opens at `http://127.0.0.1:5500/index.html`.

---

## 🧪 Testing with Two Users

1. Open `http://127.0.0.1:5500/index.html` in one browser window
2. Copy the same URL into a second browser window (or a different browser)
3. Enter a different name in each window and click **Join Chat**
4. Send messages — they appear in both windows in real time

---

## ⚙️ How It Works

### Server (`server.js`)

The server acts as a message relay. It never sends messages back to the sender — it only broadcasts to everyone else.

| Event received | What the server does |
|---|---|
| `new-user` | Saves the user's name, tells everyone else they joined |
| `send-chat-message` | Looks up the sender's name, broadcasts message to everyone else |
| `disconnect` | Tells everyone else the user left, removes them from memory |

### Client (`script.js`)

| Event emitted | When |
|---|---|
| `new-user` | User submits their name in the join modal |
| `send-chat-message` | User submits a message |

| Event received | What happens |
|---|---|
| `chat-message` | Draws an incoming message bubble |
| `user-connected` | Shows a "X joined the chat" system pill |
| `user-disconnected` | Shows a "X left the chat" system pill |

---

## 🛠️ Troubleshooting

**`EADDRINUSE: address already in use :::3001`**

Another process is already using port 3001. Open Command Prompt (not Git Bash) and run:

```cmd
netstat -ano | findstr :3001
taskkill /PID <PID_NUMBER> /F
```

Then start the server again.

**Page stuck on "Connecting…"**

Verify the server is running by visiting `http://localhost:3001/socket.io/socket.io.js` in your browser. You should see JavaScript code. If not, restart the server.

**Messages not appearing in the other window**

Make sure both browser windows are on the same URL format. Do not mix `file://` and `http://` — always use Live Server for both.

---

## 🧰 Built With

- [Node.js](https://nodejs.org/) — JavaScript runtime for the server
- [Socket.IO](https://socket.io/) — Real-time bidirectional event communication
- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS framework (via CDN)
- [Google Fonts — Syne + DM Sans](https://fonts.google.com/) — Typography

---

## 📄 License

This project is licensed under the MIT License — feel free to use, modify, and distribute it.

---

## 🙌 Acknowledgements

Built as a learning project to understand real-time web communication with Socket.IO and Node.js.# real_time_chart

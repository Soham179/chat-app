# 💬 Real-Time Chat App

A full-stack real-time chat application built with **Spring Boot**, **WebSockets**, and **Thymeleaf**.

---

## 🚀 Features

- Real-time messaging using WebSocket + STOMP protocol
- Join and leave chat room with live notifications
- Multiple users can chat simultaneously
- Clean and responsive UI
- No database required — lightweight and simple

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot 3.2 |
| Real-Time | WebSocket + STOMP |
| Frontend | Thymeleaf + HTML + CSS |
| Build Tool | Maven |
| Language | Java 17 |
| Library | Lombok |

---

## 📁 Project Structure

```
src/main/
├── java/com/chat/app/
│   ├── config/
│   │   └── WebSocketConfig.java      # WebSocket configuration
│   ├── controller/
│   │   └── ChatController.java       # Message handling
│   ├── model/
│   │   └── ChatMessage.java          # Message model
│   └── ChatAppApplication.java       # Main entry point
└── resources/
    ├── templates/
    │   └── index.html                # Chat UI
    └── application.properties        # App config
```

---

## ⚙️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/Soham179/chat-app.git
cd chat-app
```

**2. Run the app**
```bash
mvn spring-boot:run
```

**3. Open in browser**
```
http://localhost:8080
```

> Open in two browser tabs, enter different names, and start chatting!

---

## 🔄 How It Works

```
User types message
    → Sends to /app/chat.sendMessage
    → ChatController receives it
    → Broadcasts to /topic/public
    → All connected browsers receive it instantly
```

---

## 📸 Message Types

| Type | Description |
|---|---|
| `JOIN` | Shown when a user enters the room |
| `CHAT` | Regular chat message |
| `LEAVE` | Shown when a user leaves the room |

---

## 👨‍💻 Author

**Soham** — [GitHub](https://github.com/Soham179)

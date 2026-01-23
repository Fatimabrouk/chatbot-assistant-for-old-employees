# 🤖 Chatbot Assistant for Old Employees

This project provides a chatbot platform for old employees, integrating **backend**, **frontend**, **Ollama AI**, and **PostgreSQL** services, all containerized using Docker Compose.

---

## 📋 Prerequisites

- Docker and Docker Compose installed
- A Google account to enable Google services (Tasks and Calendar)

---

## 🚀 Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Iccecube/chatbot-assistant-for-old-employees.git
cd chatbot-assistant-for-old-employees
```

---

### 2️⃣ Configure Google Connection

To enable **Google Tasks** and **Google Calendar** integration:

1. Go to the [**Google Cloud Console**](https://console.cloud.google.com/)
2. **Create a new project**
3. Enable the following APIs:
   - ✅ **Google Calendar API**
   - ✅ **Google Tasks API**
4. Create **OAuth 2.0 Client ID** credentials:
   - **Application type:** Web app
5. **Download** the `credentials.json` file
6. **Place** the `credentials.json` file inside:
```
   backend/src/main/resources/
```
7. Add your **Gmail account** as an allowed user in the OAuth consent screen settings

> [!IMPORTANT]
> Each user must create their own Google project and credentials file for proper authentication.

---

### 3️⃣ Start the Containers

Build and run all services:
```bash
docker compose up --build
```

**This will start:**

| Service | Port |
|---------|------|
| 🗄️ PostgreSQL | `5432` |
| 🤖 Ollama AI | `11434` |
| ⚙️ Backend (Spring Boot) | `8081` |
| 🎨 Frontend (React/Next.js) | `3000` |

---

### 4️⃣ Initialize TinyLlama Model

After Ollama is running, execute:
```bash
docker exec -it ollama ollama pull tinyllama
```

> **Note:** TinyLlama is a lightweight model used to prevent timeouts

---

### 5️⃣ Access the Application

- 🎨 **Frontend:** [http://localhost:3000](http://localhost:3000)
- ⚙️ **Backend:** [http://localhost:8081](http://localhost:8081)

---

## 📝 Notes Regarding the Project Design

> [!NOTE]
> The following two requirements were handled externally and connected through a **FastAPI** but replaced here with a standard **Ollama** instance:

- 📚 The chat is designed to be based on a **RAG system** with access to the company policies and internal procedures
- 🎯 The skill map suggests skills based on a dataset by analyzing the chat history

---

## 🛠️ Tech Stack

- **Backend:** Spring Boot
- **Frontend:** React/Next.js
- **Database:** PostgreSQL
- **AI Model:** Ollama (TinyLlama)
- **Containerization:** Docker & Docker Compose

---

## 📄 License

[Add your license here]

## 🤝 Contributing

[Add contribution guidelines here]

Chatbot Assistant for Old Employees
This project provides a chatbot platform for old employees, integrating backend, frontend, Ollama AI, and PostgreSQL services, all containerized using Docker Compose.
Prerequisites

A Google account to enable Google services (Tasks and Calendar)

Setup Instructions
1. Clone the Repository
bashgit clone <repository-url>
cd chatbot-assistant-for-old-employees
2. Configure Google Connection
To enable Google Tasks and Calendar integration:

Go to the Google Cloud Console.
Create a new project.
Enable the Google Calendar API and Google Tasks API.
Create OAuth 2.0 Client ID credentials:

Application type: Web app (depending on usage)


Download the credentials.json file.
Place the credentials.json file inside the backend/src/main/resources folder of this project.
Add your Gmail account as an allowed user in the OAuth consent screen settings.


⚠️ Important: Each user must create their own Google project and credentials file for proper authentication.

3. Start the Containers
Build and run all services:
bashdocker compose up --build
This will start:

PostgreSQL on port 5432
Ollama AI on port 11434
Backend (Spring Boot) on port 8081
Frontend (React/Next.js) on port 3000

4. Initialize TinyLlama Model
After Ollama is running, execute:
bashdocker exec -it ollama ollama pull tinyllama
This will download and initialize the tinyllama model (lightweight model to prevent timeouts) for the backend.
5. Access the Application

Frontend: http://localhost:3000
Backend: http://localhost:8081

Notes Regarding the Project Design
The following two requirements were handled externally and connected through a FastAPI but replaced here with a standard Ollama instance:

The chat is designed to be based on a RAG system with access to the company policies and internal procedures
The skill map suggests skills based on a dataset by analyzing the chat history

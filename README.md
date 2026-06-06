# AI Chatbot

## Overview

AI Chatbot is a conversational AI application built using Python, Streamlit, and the Groq API. The chatbot enables users to ask questions, obtain information, and engage in natural conversations through an intuitive web interface.

The application leverages Large Language Models (LLMs) hosted by Groq to generate intelligent and context-aware responses in real time.

---

## Features

* Interactive chat interface
* Real-time AI-generated responses
* Session-based chat history
* Simple and user-friendly Streamlit UI
* Powered by Groq LLM API
* Supports general-purpose conversations and question answering
* Dockerized deployment
* Environment-based configuration using `.env`

---

## Technologies Used

* Python
* Streamlit
* Groq API
* Docker
* Docker Compose
* python-dotenv

---

## Project Structure

```text
ai-chatbot/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Prerequisites

Before running the application, ensure you have:

* Python 3.10+
* Docker Desktop (optional, for containerized deployment)
* A Groq API Key

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/Guardian-22/Simple-AI-CHATBOT.git
cd ai-chatbot
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
```

An example configuration file is provided:

```env
# .env.example
GROQ_API_KEY=your_api_key_here
```

---

## Running the Application Locally

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## Docker Deployment

### Build and Run Using Docker Compose

Ensure your `.env` file contains a valid Groq API key.

Start the application:

```bash
docker compose up --build -d
```

Open the application:

```text
http://localhost:8501
```

### View Running Containers

```bash
docker ps
```

### View Logs

```bash
docker compose logs
```

### View Live Logs

```bash
docker compose logs -f
```

### Stop the Application

```bash
docker compose down
```

### Rebuild After Code Changes

```bash
docker compose up --build -d
```

---

## How It Works

1. The user enters a query through the Streamlit interface.
2. The message is sent to the Groq API.
3. A Large Language Model processes the request.
4. The AI generates a response.
5. The response is displayed in the chat interface.
6. Chat history is maintained during the active session.

---

## Example Usage

### User

```text
What is Machine Learning?
```

### AI Response

```text
Machine Learning is a branch of Artificial Intelligence that enables computers to learn patterns from data and make predictions or decisions without being explicitly programmed.
```

---

## Future Enhancements

* Persistent chat history
* Conversation export
* User authentication
* Voice-based interaction
* Multi-session support
* Theme customization
* Multiple AI model selection
* Kubernetes deployment
* CI/CD pipeline using GitHub Actions

---

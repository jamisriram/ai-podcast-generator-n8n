# 🎙️ AI Podcast Generator (n8n + Gemini + Murf + Web App)

An end-to-end AI application that generates podcast audio from user input using LLMs and text-to-speech — accessible through a web interface.

---

## 🚀 Live Demo

🌐 https://ai-podcast-genai.lovable.app/

---

## 🧠 Overview

This project transforms an n8n workflow into a **real web application** where users can:

* Enter any topic
* Generate a podcast script using AI
* Convert it into audio
* Listen instantly in the browser

---

## ⚙️ Tech Stack

* **n8n** – Workflow automation backend
* **Google Gemini** – Script generation (LLM)
* **Murf AI** – Text-to-speech (audio generation)
* **Lovable** – Frontend (no-code UI)
* **Webhook** – Backend ↔ Frontend communication

---

## 🏗️ Architecture

```text
User Input (Frontend)
        ↓
   Webhook (n8n)
        ↓
Podcast Script Generator (Gemini)
        ↓
     Murf API (TTS)
        ↓
   Audio Download
        ↓
 Respond to Webhook
        ↓
Frontend Audio Player
```

---

## 🔄 Workflow Explanation

1. User enters topic in frontend
2. Frontend sends POST request to webhook
3. n8n workflow is triggered
4. Gemini generates podcast script
5. Murf converts script → audio
6. Audio is returned to frontend
7. User plays podcast

---

## 📂 Project Structure

```text
.
├── AI Podcast Generator app.json
├── README.md
└── screenshots/
```

---

## 🔑 Setup Instructions

### 1. Import Workflow in n8n

* Open n8n
* Import `AI Podcast Generator app.json`

---

### 2. Configure Credentials

#### Gemini API

* Add Google Gemini credentials in n8n

#### Murf API

* Get API key from Murf
* Add in HTTP Request node

---

### 3. Configure Webhook

* Method: POST
* Copy webhook URL
* Use it in frontend

---

### 4. Connect Frontend

Frontend sends:

```json
{
  "text": "Your podcast topic"
}
```

---

## 📸 Screenshots


### 🎨 Application UI
<p align="center">
  <img src="screenshots/application.png" alt="Podcast Generator UI" width="800"/>
</p>

### ⚙️ n8n Workflow
<p align="center">
  <img src="screenshots/Workflow.png" alt="n8n Workflow" width="800"/>
</p>


---

## 🔥 Features

* Real-time podcast generation
* AI-powered script writing
* Instant audio playback
* No-code frontend integration

---

## 🚀 Future Improvements

* Multi-speaker podcast
* Voice selection UI
* Podcast download option
* Script preview before audio
* Save history

---

## 🧠 Learning Outcomes

* Webhook-based architecture
* LLM + TTS integration
* Full-stack AI system design
* No-code + backend integration

---

## 👨‍💻 Author

Sriram Jami

---

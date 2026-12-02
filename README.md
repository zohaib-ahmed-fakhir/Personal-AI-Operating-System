<div align="center">

<img src="assets/pai-os-banner.png" alt="PAI OS — Personal AI Operating System" width="100%">

# 🤖 PAI OS — Personal AI Operating System

### Your AI-powered assistant for tasks, productivity, and organization.

[![Built with n8n](https://img.shields.io/badge/Workflow-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Powered by Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Database](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://www.google.com/sheets/about/)

**Chat • Plan • Organize • Get Things Done**

</div>

---

## 🌟 Overview

**PAI OS (Personal AI Operating System)** is a conversational personal productivity assistant built with **n8n**, **Google Gemini**, and **Google Sheets**.

It provides a chat-based interface where users can interact with an AI assistant to manage tasks, retrieve task information, and update task statuses. Conversation memory helps maintain context across messages.

## ✨ Features

- 💬 **Conversational AI** — interact with the assistant through a chat interface.
- ➕ **Create tasks** — add new tasks to the task database.
- 📋 **Retrieve tasks** — ask the assistant to show saved tasks.
- 🔄 **Update task status** — update task information in Google Sheets.
- 🧠 **Conversation memory** — maintain conversational context with Simple Memory.
- ⚡ **AI-powered responses** — use Google Gemini for natural-language understanding.

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini 2.5 Flash | AI model |
| Google Sheets | Task data storage |
| n8n AI Agent | Understands requests and coordinates tools |
| Simple Memory | Conversation context |

## 🔄 How It Works

```mermaid
flowchart LR
    A[💬 Chat Trigger] --> B[🤖 AI Agent]
    C[✨ Gemini Chat Model] -.-> B
    D[🧠 Simple Memory] -.-> B
    B --> E[➕ Create Task]
    B --> F[📋 Get Tasks]
    B --> G[🔄 Update Task]
    E --> H[(📊 Google Sheets)]
    F --> H
    G --> H
```

The user sends a message through the chat interface. The AI Agent interprets the request and uses the relevant Google Sheets tool to create, retrieve, or update task data.

## 🚀 Setup Guide

### 1. Import the workflow

1. Download the workflow JSON from this repository.
2. Open your n8n instance.
3. Import the JSON workflow into n8n.

### 2. Configure credentials

- Add your own **Google Gemini API** credential.
- Connect your own **Google Sheets** account.
- Assign the credentials to the corresponding nodes.

### 3. Prepare the task database

Create a Google Spreadsheet named `PAI_OS_Database` and add a sheet with these column headers:

| Task_ID | Task | Due_Date | Priority | Status |
|---|---|---|---|---|
| 1 | Example task | 2026-12-04 | High | Pending |

Make sure the Google Sheets nodes in the imported workflow point to your own spreadsheet and correct sheet.

### 4. Test the workflow

Send a few test messages through the n8n chat interface, such as:

- `Show my tasks`
- `Add a task: Finish my project`
- `Update task 1`

Check the Google Sheet to confirm that changes are saved correctly.

## 🔐 Security Notes

- **Never commit API keys, OAuth tokens, passwords, or private credentials.**
- Configure credentials inside your own n8n instance.
- Review exported workflow JSON before sharing it publicly.
- Replace personal spreadsheet IDs and private webhook/chat URLs before making a repository public.
- Use a private repository while the workflow contains personal configuration or data.

## 🗺️ Roadmap

- [ ] Improve task update handling and validation
- [ ] Add date-based task filtering
- [ ] Add daily and weekly productivity summaries
- [ ] Explore calendar integration
- [ ] Add reminder workflows

## 📌 Project Status

**Early development.** The current version focuses on conversational task creation, retrieval, and updates using Google Sheets.

## 👨‍💻 Author

**Zohaib Ahmed**  
BSAI Student | AI & Automation Enthusiast

---

<div align="center">

**Built with curiosity, automation, and AI.** 💙

</div>

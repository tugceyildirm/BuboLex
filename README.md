# 🦉 BuboLex | Backend & AI/RAG Development

BuboLex is an AI-powered legal education and exam preparation platform designed for law students preparing for the Legal Professions Entrance Examination (HMGS).

The platform combines real-time communication, AI-powered learning features, and Retrieval-Augmented Generation (RAG) to provide context-aware legal question generation, answer evaluation, and personalized learning experiences.

**My Role:** Backend & AI Developer

My primary contributions focused on Express.js backend development, real-time communication infrastructure, AI integrations, and RAG-based document retrieval.

---

## 📸 Project Overview

### Welcome Page
![Welcome](assets/welcome.png)

### Platform Features
![Features](assets/features.png)

### Dashboard
![Dashboard](assets/dashboard.png)

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js, Socket.IO |
| AI Integration | Google Gemini API |
| RAG & Embeddings | RAG, Gemini Embeddings, Semantic Search |
| Database | PostgreSQL, Supabase, pgvector |
| ORM | Prisma |
| Service Communication | Axios, REST API |
| Authentication | JWT |

---

## 👨‍💻 My Contributions

### Backend Development
- Developed an Express.js backend service for AI and real-time application workflows.
- Implemented Socket.IO event handling for real-time communication.
- Integrated the Express.js service with the main NestJS backend using Axios and REST APIs.
- Developed backend operations for practice cases, user activities, statistics, and leaderboards.
- Implemented in-memory caching, request throttling, and error handling mechanisms.

### AI & RAG Development
- Integrated Google Gemini models for HMGS question generation, legal case generation, answer evaluation, and performance analysis.
- Developed RAG-based document retrieval using Supabase Vector Database.
- Generated 768-dimensional embeddings using `gemini-embedding-2`.
- Implemented semantic similarity search and contextual information retrieval.
- Developed data processing and batch embedding workflows for legal datasets.

---

## 🧠 AI Assistant & RAG Workflow

The AI assistant uses RAG to retrieve relevant legal documents and provide contextual information for AI-generated responses.

![AI Assistant](assets/ai-assistant.png)

```mermaid
flowchart TD
    A["User Question / Legal Topic"] --> B["Gemini Embedding Model"]
    B --> C["Supabase Vector Database"]
    C --> D["Semantic Similarity Search"]
    D --> E["Relevant Legal Documents"]
    E --> F["Context Preparation"]
    F --> G["Google Gemini API"]
    G --> H["Generated Response"]
```

---

## ⚡ Real-Time Backend Architecture

A separate Express.js service handles AI processing and real-time communication, while communicating with the main NestJS backend through REST APIs.

```mermaid
flowchart TB
    A["Frontend"] <-->|"Socket.IO"| B["Express.js AI & Realtime Backend"]
    B <-->|"Axios / REST API"| C["NestJS Main Backend"]
    B --> D["AI Services"]
    D --> E["Google Gemini API"]
    D --> F["RAG Services"]
    F --> G["Supabase Vector Database"]
    B --> H["Prisma ORM"]
    H --> I["PostgreSQL"]
```
```

## 📊 Application Screenshots

### User Profile
![User Profile](assets/user.png)

### Practice Cases
![Practice Cases](assets/practice.png)

### Studies
![Studies](assets/studies.png)

### Notes
![Notes](assets/notes.png)

### Community Forum
![Forum](assets/forum.png)

### Forum Posts
![Posts](assets/post.png)

### Leaderboard
![Leaderboard](assets/leaderboard.png)

### Performance Analytics
![Analytics](assets/analyze.png)

---

## 🎯 Key Technical Areas

- Backend Service Development
- REST API Integration
- Real-Time Communication
- Socket.IO Event Management
- Generative AI Integration
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings & Semantic Search
- Supabase & PostgreSQL
- Caching & Error Handling
- Data Processing & Integration

---

## ℹ️ Project Information

BuboLex was developed as a collaborative team project. This README presents the project and highlights my individual contributions, particularly in **Express.js backend development, real-time communication, AI integration, and RAG infrastructure**.

The source code is maintained separately and is not publicly available in this showcase repository.

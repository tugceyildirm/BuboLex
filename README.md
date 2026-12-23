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

### 1. Backend Development

- Developed an Express.js-based backend service for AI and real-time application workflows.
- Implemented Socket.IO event handlers for real-time communication and application updates.
- Integrated the AI service with the main NestJS backend through Axios and REST API requests.
- Implemented JWT-based Socket.IO authentication.
- Developed backend operations for practice cases, question attempts, favorites, and user activity records.
- Implemented user statistics, leaderboard data processing, and dashboard data services.
- Applied in-memory caching strategies to reduce repeated database and API requests.
- Implemented error handling, request throttling, and retry mechanisms.

### 2. AI Integration

Integrated Google Gemini models into the platform to support:

- HMGS-style multiple-choice question generation.
- Legal practice case generation.
- User answer evaluation and feedback generation.
- AI-powered performance analysis and coaching reports.

### 3. RAG & Vector Database

- Generated 768-dimensional embeddings using the `gemini-embedding-2` model.
- Integrated Supabase Vector Database for storing and retrieving embedded legal documents.
- Implemented semantic similarity search through Supabase RPC functions.
- Retrieved relevant legal documents, past examination questions, and question bank data.
- Prepared retrieved documents as contextual information for Gemini prompts.
- Developed data normalization, classification, batch embedding, and vector database ingestion processes.

---

## 🧠 AI Assistant & RAG

The AI assistant uses retrieved legal documents as contextual information when generating responses.

![AI Assistant](assets/ai-assistant.png)

## 🧠 AI & RAG Workflow

The RAG pipeline retrieves relevant legal documents and uses them as contextual information for AI-generated responses.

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

## ⚡ Real-Time Backend Architecture

The platform uses a separate Express.js service for AI processing and real-time communication. This service communicates with the main NestJS backend through REST API requests.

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

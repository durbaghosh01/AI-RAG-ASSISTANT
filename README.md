# 🤖 AI-Powered RAG Document Assistant

An AI-powered **Retrieval-Augmented Generation (RAG) Document Assistant** that allows users to upload PDF or TXT documents and ask questions based on the information contained in those documents.

The system extracts text from documents, divides the text into meaningful chunks, generates vector embeddings, performs similarity search using FAISS, and uses **Ollama with Llama 3.1** to generate context-aware answers.

---

## 🚀 Features

- 📄 Upload PDF and TXT documents
- 🔍 Extract text from uploaded documents
- ✂️ Split documents into smaller text chunks
- 🧠 Generate semantic embeddings using Sentence Transformers
- ⚡ Fast similarity search using FAISS
- 🤖 Generate answers using Ollama and Llama 3.1
- 💬 Ask questions about uploaded documents
- 🚫 Avoid answers based on outside knowledge
- 🌐 FastAPI backend
- 🖥️ HTML, CSS and JavaScript frontend
- 🔗 REST API communication between frontend and backend
- 🌍 CORS support for frontend-backend communication

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────┐
                    │      User           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     Frontend        │
                    │  HTML/CSS/JavaScript│
                    └──────────┬───────────┘
                               │
                         HTTP Requests
                               │
                               ▼
                    ┌──────────────────────┐
                    │     FastAPI         │
                    │      Backend        │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        ┌─────────────────┐        ┌─────────────────┐
        │ Document        │        │ Question        │
        │ Processing      │        │ Processing      │
        └────────┬────────┘        └────────┬────────┘
                 │                          │
                 ▼                          ▼
        ┌─────────────────┐        ┌─────────────────┐
        │ Text Chunking   │        │ FAISS Search    │
        └────────┬────────┘        └────────┬────────┘
                 │                          │
                 ▼                          ▼
        ┌─────────────────┐        ┌─────────────────┐
        │ Sentence       │        │ Relevant        │
        │ Transformers   │        │ Context         │
        └────────┬────────┘        └────────┬────────┘
                 │                          │
                 ▼                          ▼
        ┌──────────────────────────────────────────┐
        │              Ollama                     │
        │              Llama 3.1                  │
        └─────────────────────┬────────────────────┘
                              │
                              ▼
                       Generated Answer

# DocMind AI 🧠

Chat with your PDF documents using RAG (Retrieval-Augmented Generation), LangChain, ChromaDB, and Gemini AI.

## Tech Stack
- **Frontend**: Angular 17+
- **Backend**: Node.js + Express
- **AI Orchestration**: LangChain.js
- **Vector Database**: ChromaDB
- **LLM + Embeddings**: Google Gemini API
- **Database**: MySQL

---

## Prerequisites

- Node.js 18+
- Python 3.8+ (for ChromaDB server)
- MySQL running locally
- Gemini API Key → https://aistudio.google.com/app/apikey

---

## Setup Steps

### 1. Start ChromaDB (Vector Database)
```bash
pip install chromadb
chroma run --host localhost --port 8000
```

### 2. Setup MySQL Database
```sql
CREATE DATABASE docmind_ai;
```

### 3. Configure Backend
Edit `backend/.env`:
```
GEMINI_API_KEY=your_actual_gemini_api_key
DB_PASSWORD=your_mysql_password
```

### 4. Run Backend
```bash
cd backend
npm run dev
```
Backend runs on → http://localhost:3000

### 5. Run Frontend
```bash
cd frontend
npm install
ng serve
```
Frontend runs on → http://localhost:4200

---

## How to Use
1. Open http://localhost:4200
2. Upload a PDF using the left panel
3. Wait for "indexed" confirmation
4. Click the document to start chatting
5. Ask any question about the document!

---

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/documents | List all documents |
| POST | /api/documents/upload | Upload PDF |
| DELETE | /api/documents/:id | Delete document |
| POST | /api/chat/session | Create chat session |
| GET | /api/chat/session/:id | Get chat history |
| POST | /api/chat/message | Send message |

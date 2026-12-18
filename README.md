# AI-Powered University Knowledge Assistant

![React](https://img.shields.io/badge/React-17263C?style=flat-square&logo=react&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-17263C?style=flat-square&logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-17263C?style=flat-square&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-17263C?style=flat-square&logo=sqlite&logoColor=white)

Find a past exam paper by subject, semester and year, then ask a question about its contents. The assistant identifies matching passages and returns source filenames so students can check the original paper.

[Web app](frontend/src) · [Retrieval and chat](backend/app/main.py) · [Database configuration](backend/app/database.py) · [API tests](backend/tests/test_api.py)

## Architecture

```mermaid
flowchart TD
  UI[React client] -->|PDF and metadata| API[FastAPI]
  API --> Files[(PDF storage)]
  API --> Meta[(SQL metadata)]
  API --> Extract[Extract text and split into chunks]
  Extract --> Index[In-memory vector index]
  UI -->|Question| Chat[Chat route]
  Chat --> Index
  Index --> Match{Matching passages?}
  Match -->|Yes| Sources[Excerpt and filenames]
  Match -->|No| AI[Model or fallback answer]
```

## How it works

1. **Upload.** The resources page sends a PDF to `POST /api/resources/upload`. The service organizes files by degree, course, semester and academic year. SQLAlchemy stores the metadata.
2. **Index.** The backend extracts text, splits it into overlapping chunks and indexes their vectors in memory. Startup reloads saved resources to rebuild the index.
3. **Search.** `GET /api/resources/search` retrieves up to five matches. `POST /api/chat` uses up to three. When chat finds a match, it builds a response from the retrieved text. Without a match it calls the AI service, which can return a fallback answer.

## Run locally

Use Python in an activated virtual environment and Node.js with npm. From the project root, configure `backend/.env` with a private `JWT_SECRET`. For a local demo set `DATABASE_URL=sqlite:///./demo.db` and `ENABLE_AI_MODEL=false`. Keep credentials out of Git.

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Check [API health](http://localhost:8000/api/health) and [interactive docs](http://localhost:8000/docs). In a second terminal from the repository root run

```bash
cd frontend
npm ci
npm run dev
```

Open [the web app](http://localhost:5173). To use another backend, set `VITE_API_BASE_URL` in the frontend environment and restart Vite.

## Try a retrieval test

Upload a text-based DBMS paper you have permission to use. Search for a distinctive phrase from one question, then ask about that topic in chat. Check the returned filename and compare the excerpt with the PDF. A scan without a text layer may need OCR first.

# FileChat

Chat with your PDFs. Upload a document, ask questions about it, and get answers based on what's actually inside it.

> 🚧 **Work in progress:** PDF upload and storage work now. The question-answering (RAG) part is being built.

## How it works
1. You upload a PDF.
2. The text is split into small chunks, and each chunk is turned into an embedding (a list of numbers that captures its meaning).
3. When you ask a question, FileChat finds the chunks most similar to your question.
4. Those chunks are sent to an LLM, which writes an answer based on them.

## Tech stack
- **Backend:** Python, FastAPI, SQLAlchemy
- **Database:** PostgreSQL with **pgvector** (stores the embeddings)
- **Embeddings:** all-MiniLM-L6-v2 (384 dimensions)
- **Setup:** Docker and Docker Compose

## What works now
| Endpoint | What it does |
|---|---|
| `GET /health` | Checks that the API and database are running |
| `POST /documents` | Uploads a PDF |
| `GET /documents` | Lists uploaded PDFs, newest first |
| `DELETE /documents/{id}` | Deletes a PDF and everything linked to it |

## Run it locally
1. Create a `.env` file in the project root:
   ```env
   POSTGRES_USER=filechat
   POSTGRES_PASSWORD=yourpassword
   POSTGRES_DB=filechat
   DATABASE_URL=postgresql+psycopg://filechat:yourpassword@db:5432/filechat
   ```
2. Start everything:
   ```bash
   docker compose up --build
   ```
3. Open **http://localhost:8000/docs** to try the API in your browser.

## Coming next
- [ ] Extract text from PDFs and split it into chunks
- [ ] Generate and store embeddings
- [ ] Chat endpoint with LLM answers
- [ ] Simple web interface

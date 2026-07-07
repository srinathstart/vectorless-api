# Vectorless API

A stateless PDF chatbot API built with FastAPI. Instead of using embeddings and a vector
database, it uses the LLM itself to progressively narrow down relevant content in three steps:

1. **Select documents** – pick which uploaded PDFs likely contain the answer.
2. **Find pages** – pick the relevant pages within those documents.
3. **Generate answer** – answer the question using only those pages, with page citations.

The server keeps no state: the client uploads PDFs, receives the extracted text back, and
sends that text along with each chat request.

## Endpoints

- `POST /upload` – Upload PDF files and get back extracted per-page text.
- `POST /chat/stream` – Ask a question and receive a streaming (SSE) answer.
- `GET /health` – Health check.

## Requirements

- Python 3.9+
- An OpenAI API key

## Setup & Run

1. Create a `.env` file in the project root with your OpenAI API key:

   ```
   OPENAI_API_KEY=your_openai_api_key_here
   ```

2. Start the project using the provided script:

   ```bash
   ./start.sh
   ```

   This creates a virtual environment, installs dependencies, and starts the server.

   Or run it manually:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

3. The server runs at `http://localhost:8000`.
   Interactive API docs are available at `http://localhost:8000/docs`.

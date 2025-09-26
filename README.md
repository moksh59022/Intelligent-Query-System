# Intelligent Query System

## Overview

AI-powered system for processing documents and answering questions using Groq and vector-based retrieval. Parses queries, retrieves relevant clauses, and generates detailed explanations.

---

## Features

* Document chunking and vector embeddings
* Intelligent clause retrieval
* LLM-powered query parsing and decision-making
* Secure token-based API
* Health check endpoint

---

## Tech Stack

* **Backend:** FastAPI
* **AI:** Groq LLM
* **Vector Store:** In-memory embeddings
* **Deployment:** Docker & Docker Compose

---

## Installation

```bash
git clone <repo-url>
cd intelligent-query-system
pip install -r requirements.txt
```

Set environment variables in `.env`:

```
BEARER_TOKEN=<your_token>
GROQ_MODEL=<your_model>
EMBEDDING_MODEL=<your_embedding_model>
```

---

## Running

### Local

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker

```bash
docker-compose up
```

---

## API Endpoints

* **GET /** – System info
* **GET /health** – Health status
* **POST /hackrx/run** – Process queries

  * **Headers:** `Authorization: Bearer <token>`
  * **Body:**

    ```json
    { "documents": ["doc text"], "questions": ["Your question?"] }
    ```
  * **Response:**

    ```json
    { "answers": ["Answer 1", "Answer 2"] }
    ```

---

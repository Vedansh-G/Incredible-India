# RAG pipeline

## Overview

The AI service is a separate Flask application in `ai/`. It does not use a framework such as LangChain in the checked-in pipeline. Its retrieval implementation combines a Sentence Transformers model, a FAISS index, and a pickle file containing the text documents. PostgreSQL supplies current destination context and a few direct answers. The general answer is generated through Groq chat completions.

```mermaid
flowchart TD
    Build["ai/build_embeddings.py"] -->|"SELECT * FROM touristsite"| DB[("PostgreSQL")]
    Build -->|"all-MiniLM-L6-v2 encode"| Emb["Destination embeddings"]
    Emb --> Index["FAISS IndexFlatL2"]
    Build --> Docs["vector_store/docs.pkl"]
    User["React AIChatPage"] -->|"POST /chat: question, touristId"| Flask["ai/app.py"]
    Flask --> Bot["ai/chatbot.py"]
    Bot -->|"destination row / dynamic values"| DB
    Bot -->|"question or destination context + question"| Encoder["SentenceTransformer encoder"]
    Encoder -->|"query vector"| Index
    Index -->|"top 3 indexes"| Bot
    Docs -->|"retrieved text"| Bot
    Bot -->|"prompt with context"| Groq["Groq llama-3.3-70b-versatile"]
    Groq --> Bot
    Bot --> Flask
    Flask -->|"JSON {answer}"| User
```

## Data ingestion and index creation

`ai/build_embeddings.py` performs these steps:

1. Loads dotenv values and connects to PostgreSQL with `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME`.
2. Executes `SELECT * FROM touristsite`.
3. Formats each returned row into a text document containing name, category, description, address, timings, best season, and additional `ai_context` information. The code uses row positions, so the exact column order is an implicit schema dependency.
4. Encodes all formatted documents with `SentenceTransformer("all-MiniLM-L6-v2")`.
5. Creates a `faiss.IndexFlatL2` index using the embedding dimension and adds the embeddings.
6. Writes the index to `vector_store/tourist.index` and the corresponding text list to `vector_store/docs.pkl`.

Each destination record is represented as one text document. The script rewrites the local index and pickle file; run it with the `ai` directory as the working directory because both output paths are relative.

## Request-time flow

1. `src/pages/AIChatPage.jsx` first fetches destination details from `GET /api/tourists/:id` to create a greeting.
2. When a question is sent, the page posts `{ "question": "...", "touristId": "<route id>" }` to `http://localhost:8000/chat`.
3. `ai/app.py` reads `question` and the optional `touristId`, calls `ask_ai`, and returns `{ "answer": ... }`.
4. `ask_ai` looks up the selected tourist's name, description, timings, season, and `ai_context` from PostgreSQL. That row is appended as selected-page context and also prefixed to the retrieval search query.
5. The service embeds the search query and asks FAISS for the three nearest document indexes using L2 distance.
6. The corresponding strings from `documents` are concatenated as retrieved context.
7. `chatbot.py` builds a prompt instructing the model to use only supplied information and admit when it is insufficient, then calls Groq using model `llama-3.3-70b-versatile`.
8. The model's first choice message content is returned as the answer.

```mermaid
sequenceDiagram
    actor User
    participant UI as AIChatPage
    participant Flask as Flask /chat
    participant SQL as PostgreSQL
    participant Encoder as all-MiniLM-L6-v2
    participant FAISS as IndexFlatL2
    participant Groq as Groq chat completions
    User->>UI: Submit question
    UI->>Flask: JSON question and touristId
    Flask->>SQL: Get selected destination context
    SQL-->>Flask: Destination fields
    Flask->>Flask: Check direct-answer keywords
    alt Weather / total bookings / slots branch matched
        Flask->>SQL: Direct dynamic query when applicable
        Flask-->>UI: Direct response text
    else General question
        Flask->>Encoder: Encode question (+ selected destination context)
        Encoder->>FAISS: Search k=3
        FAISS-->>Flask: Nearest document indexes
        Flask->>Groq: Prompt + destination context + retrieved text
        Groq-->>Flask: Generated answer
        Flask-->>UI: JSON {answer}
    end
```

## Direct-answer branches

Before RAG, `ask_ai` checks lowercase question text for specific substrings:

- Weather and selected booking-related questions can take direct-data branches before the general retrieval flow.

These branches are selected by checking the question text. If a direct branch does not return a result, processing continues into RAG.

## Prompt and model

The prompt includes:

- A tourism-assistant instruction.
- Selected destination/page context, if the `touristId` resolved.
- Up to three retrieved document strings.
- The user's question.
- Instructions not to assume facts and to say when information is insufficient.

The API client is initialized from `GROQ_API_KEY`. The executed code uses Groq chat completions with `llama-3.3-70b-versatile`.

## Files and artifacts

| Path | Role |
|---|---|
| `ai/app.py` | Flask `POST /chat` endpoint |
| `ai/chatbot.py` | Direct-answer branches, retrieval, prompt, Groq call |
| `ai/build_embeddings.py` | Reads destination records and generates the FAISS index/documents |
| `ai/dynamic_data.py` | PostgreSQL query helpers |
| `ai/weather.py` | OpenWeatherMap lookup |
| `ai/vector_store/tourist.index` | Checked-in FAISS index binary |
| `ai/vector_store/docs.pkl` | Checked-in pickled document list |

## Runtime notes

The service reads the FAISS index and document list from `ai/vector_store/` relative to its working directory. Rebuild the artifacts after changing destination source data so that the index and its corresponding document text remain aligned.

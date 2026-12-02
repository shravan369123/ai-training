# Day 1: Simple FAQ Assistant using RAG

A basic Retrieval-Augmented Generation (RAG) assistant for an online shopping platform that answers customer questions about delivery, returns, refunds, payment methods, and order cancellations.

## Tech Stack
- **Framework:** LangChain
- **Embeddings:** HuggingFace (`sentence-transformers/all-MiniLM-L6-v2`)
- **Vector Database:** FAISS
- **LLM:** Google Gemini (`gemini-3.5-flash-lite`)

## Features
- 12 predefined online shopping FAQs stored as vector embeddings in FAISS.
- Semantic similarity search with an L2 distance threshold to filter out irrelevant matches.
- Grounded prompt engineering to prevent hallucinations and handle out-of-scope questions gracefully.
- Interactive input loop to ask custom questions in real time.

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
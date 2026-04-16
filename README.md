# CloudRAG

CloudRAG is a Python-based Retrieval-Augmented Generation (RAG) project built to experiment with cloud-hosted language models and grounded question answering.

Instead of using a large multi-folder template structure, this repository keeps the implementation simple and focused in a small codebase. The goal is to understand and demonstrate the core RAG pipeline in a practical way.

## What this project does

CloudRAG follows a basic Retrieval-Augmented Generation workflow:

1. Take a user query
2. Retrieve relevant context from the knowledge source
3. Attach the retrieved context to the prompt
4. Generate a grounded response using a cloud-hosted LLM

This helps reduce hallucinations and improves response quality for document-aware or knowledge-aware question answering.

## Key Features

- Simple Python implementation of the RAG flow
- Cloud-based LLM integration
- Context retrieval before answer generation
- Lightweight and easy-to-understand project structure
- Suitable for experimentation, learning, and backend AI prototyping

## Tech Stack

- Python
- Cloud LLM integration
- Retrieval-Augmented Generation (RAG)
- Prompt construction with retrieved context

## Project Structure

```bash
CloudRAG/
│
├── app.py             # Main application logic
├── requirements.txt   # Python dependencies
├── README.md          # Project documentation
└── LICENSE            # License file

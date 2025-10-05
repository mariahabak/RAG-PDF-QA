# RAG-PDF-QA (Jupyter Notebook)

This project implements a **Retrieval-Augmented Generation (RAG)** system using PDFs as the knowledge base, all inside a Jupyter Notebook.

You can ask questions about the content of your PDFs, and the system retrieves relevant information and generates concise answers.

## Features
- Load single or multiple PDFs.
- Split PDFs into manageable chunks for better retrieval.
- Create a FAISS vector store with embeddings.
- Use a HuggingFace LLM (`flan-t5-base`) to answer questions.
- Interactive mode in the notebook to query the system.

## Requirements
- Python 3.9+
- Packages: `langchain_community`, `langchain_huggingface`, `faiss-cpu`, `PyMuPDF`, `sentence-transformers`, `numpy`

Install dependencies with:
```bash
pip install -r requirements.txt



# RAG Pipeline (LangChain + ChromaDB)

This repository contains a Retrieval-Augmented Generation (RAG) workflow built in Jupyter notebooks.

## Project Structure

- `notebooks/pipeline.ipynb`: End-to-end ingestion, chunking, embedding, retrieval, and answer generation pipeline.
- `notebooks/documents.ipynb`: Supporting notebook for document exploration/workflows.
- `data_files/`: Source documents (`pdf_files/`, `text_files/`).
- `chroma_db/`: Local Chroma persistent vector store (generated at runtime).
- `requirements.txt`: Python dependencies.

## Requirements

- Python 3.10+
- Pip

## Setup

1. Create and activate a virtual environment.

```bash
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Configure environment variables.

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

## Run

1. Open `notebooks/pipeline.ipynb`.
2. Run cells in order.
3. Ensure your API key is available through environment variables (`.env` or system environment).

## Notes

- Do not hardcode API keys in notebooks or scripts.
- `chroma_db/` is local generated data and is ignored from git.
- Keep `.env` private.

## Suggested First Commit

```bash
git add .
git commit -m "Initial RAG pipeline setup"
```

# RAG Codebase Chat

A learning project from the Activeloop RAG course that builds a retrieval-augmented generation pipeline over GitHub repositories with LlamaIndex, OpenAI embeddings, and Deep Lake.

The app loads selected files from a GitHub repository, stores embeddings in a local Deep Lake vector store, and lets you ask questions about the codebase.

## What It Demonstrates

- Loading repository files with `GithubRepositoryReader`
- Building a `VectorStoreIndex` with LlamaIndex
- Persisting vectors in Deep Lake
- Querying indexed code through a LlamaIndex query engine
- Keeping API keys out of source control with `.env`

## Setup

Create and activate a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create your local `.env` file:

```bash
cp .env.example .env
```

Fill in:

```bash
OPENAI_API_KEY=your_openai_key
GITHUB_TOKEN=your_github_token
DATASET_PATH=./deeplake/repository_vector_store
```

`ACTIVELOOP_TOKEN` is only required if you switch `DATASET_PATH` to a cloud path such as `hub://your-org/repository_vector_store`.

## Run

```bash
python main.py
```

Paste a GitHub repository URL when prompted:

```text
https://github.com/owner/repository
```

The script indexes `.py`, `.js`, `.ts`, and `.md` files, asks an initial test question, then starts an interactive Q&A loop.

## Security Notes

- `.env` is ignored by Git and should never be committed.
- Local vector stores under `deeplake/` are ignored.
- Use a GitHub token with the minimum permissions needed to read the repositories you want to index.
- For public demos, use small public repositories to keep embedding cost and runtime predictable.

## Course Notes

The original course examples use some older LlamaIndex APIs, including `download_loader` and `GPTVectorStoreIndex`. This project uses current imports such as `GithubRepositoryReader` and `VectorStoreIndex`.

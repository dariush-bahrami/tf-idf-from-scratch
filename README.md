# TF-IDF from Scratch

Companion notebook for the blog post [*TF-IDF From Scratch: Teaching a Computer to Find the Right Document*](https://dariush-bahrami.github.io/posts/tf-idf/).

The post explains the intuition behind TF-IDF and cosine similarity. This repo runs the same pipeline end to end — ten short news snippets, one query, standard-library Python only — so you can inspect every intermediate step as you read.

## What it does

Given a text query, the notebook ranks a small document collection by relevance:

1. **Tokenize** documents and query (lowercase, strip punctuation, split on whitespace)
2. **Build a vocabulary** from the collection
3. **Compute IDF** once for the whole corpus
4. **Compute TF-IDF vectors** for each document and the query
5. **Score** each document with **cosine similarity** and return the best match

The default query is `"automated heart surgery"`, which correctly surfaces `doc_10.txt` — the snippet about automated robotic heart surgery — while unrelated topics (ML, space, other health stories) score zero or near zero.

## Project layout

```
.
├── notebook.ipynb          # step-by-step TF-IDF implementation
├── data/news_snippets/     # ten .txt documents used in the demo
├── pyproject.toml
└── uv.lock
```

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended) or another way to install dev dependencies

Runtime code in the notebook uses only the Python standard library (`math`, `pathlib`, `string`). Dev dependencies (`ipykernel`, `ipywidgets`) are only needed to run the notebook.

## Getting started

From the project root, install dependencies and open the notebook:

```bash
uv sync
uv run jupyter notebook notebook.ipynb
```

If you use a virtual environment manually:

```bash
python -m venv .venv
source .venv/bin/activate
pip install ipykernel ipywidgets
jupyter notebook notebook.ipynb
```

Run the cells top to bottom. Change the `query` variable and re-run from the scoring section to see how rankings shift.

## Further reading

The notebook is a hands-on companion to the blog post, which goes deeper on the math, result interpretation, and where TF-IDF still shines versus modern embedding-based search.

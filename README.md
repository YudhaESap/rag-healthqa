# HealthQA — Retrieval-Augmented Question Answering Prototype

A small, educational RAG prototype for retrieving passages from a health-article CSV and passing the retrieved context to a text-generation model.

The project demonstrates the core retrieval-and-generation loop with **Sentence Transformers**, **FAISS**, and **Hugging Face Transformers**. It is a technical demonstration—not a clinically validated decision-support system.

> **Safety notice:** This repository is for software demonstration and learning only. It is not medical advice, does not diagnose or treat conditions, and must not be used to make patient-care decisions. Generated answers can be incomplete, inaccurate, or unsupported by the retrieved passages. Verify health information with qualified clinical sources and professionals.

## What it demonstrates

1. Load a small corpus of health-article passages from `data/health_articles.csv`.
2. Encode the passages with `sentence-transformers/all-MiniLM-L6-v2`.
3. Build an in-memory FAISS `IndexFlatL2` vector index.
4. Retrieve the top-`k` passages for a question.
5. Insert the retrieved text and question into a prompt.
6. Generate continuation text with a Hugging Face `text-generation` pipeline.

### Architecture

```mermaid
flowchart TD
    A[health_articles.csv] --> B[Sentence Transformer embeddings]
    B --> C[FAISS IndexFlatL2]
    D[User question] --> E[Query embedding]
    E --> C
    C --> F[Top-k retrieved passages]
    D --> G[Prompt construction]
    F --> G
    G --> H[Hugging Face text-generation pipeline]
    H --> I[Generated text]
```

## Technology

| Component | Implementation |
|---|---|
| Language | Python 3 |
| Embeddings | Sentence Transformers: `all-MiniLM-L6-v2` |
| Vector search | FAISS `IndexFlatL2` |
| Generation | Hugging Face Transformers `pipeline("text-generation")` |
| Default generator | `gpt2` |
| Corpus | CSV file with `title` and `text` columns |
| Demonstration | Jupyter notebook |

## Repository layout

```text
rag-healthqa/
├── data/
│   └── health_articles.csv
├── examples/
│   └── trace_results.csv
├── notebook/
│   ├── evaluation.py
│   └── rag_pipeline.ipynb
├── src/
│   ├── config.py
│   ├── generator.py
│   ├── retriever.py
│   └── utils.py
├── requirements.txt
└── README.md
```

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/YudhaESap/rag-healthqa.git
cd rag-healthqa
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\\Scripts\\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook notebook/rag_pipeline.ipynb
```

The notebook initializes the retriever and generator, retrieves passages for an example question, and prints the generated text. The first run may download the embedding and generation models.

### 5. Run the example grounding check

```bash
python notebook/evaluation.py
```

The current evaluation script reads the manually annotated `examples/trace_results.csv` file and reports the proportion of rows whose `grounded` field is marked true. This is a small illustrative check, **not** a comprehensive or independently validated measure of factual accuracy, clinical safety, or hallucination rate.

## Example

Question:

> What are the symptoms of chronic kidney disease?

The retriever searches the CSV corpus and returns the nearest passages. Those passages are added to a prompt before generation.

The output is model-generated text. Retrieval can provide relevant context, but it does not guarantee that every statement in the answer is supported by that context.

## Current limitations and next steps

This repository is intentionally small and should be treated as a prototype.

- The included corpus contains only a few short example records; retrieval quality will not generalize to a broad medical knowledge base.
- The retriever uses a basic dense-vector search setup with an in-memory FAISS index.
- The default `gpt2` text-generation model is a general language model, not a clinically tuned or instruction-following medical model.
- The prompt provides retrieved context but does not enforce claim-level citations or verify that each generated statement follows from the context.
- The included grounding CSV is a tiny, manually labeled example set; it is not a robust benchmark.
- There is no clinical validation, prospective evaluation, access control, or production monitoring.

Potential improvements include a larger and properly licensed corpus, source-level citations, retrieval and answer-quality metrics, adversarial testing, clinician review, and explicit abstention when relevant evidence is not retrieved.

## Maintainer

**Yudha E. Saputra, RPh**  
Healthcare AI · Health Data Science · Clinical Research

- Portfolio: [yudhaesaputra.netlify.app](https://yudhaesaputra.netlify.app)
- LinkedIn: [linkedin.com/in/yudhaesaputra](https://www.linkedin.com/in/yudhaesaputra/)
- GitHub: [@YudhaESap](https://github.com/YudhaESap)

---

*This project is shared as an educational software prototype. It is not a medical device or a substitute for professional medical judgment.*

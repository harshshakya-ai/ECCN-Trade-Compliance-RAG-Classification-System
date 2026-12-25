# ECCN Classification Service (RAG-Based)

## Overview

This project implements a production-style ECCN classification service that maps product descriptions to the appropriate Export Control Classification Number (ECCN) using semantic retrieval and LLM-based decision-making.

Instead of depending on rigid rule-based matching or direct LLM classification, the system uses a Retrieval-Augmented Generation (RAG) pipeline to improve accuracy, safety, and explainability in a regulatory context.

### High-Level Workflow

```text
Product Description
        ↓
Semantic Retrieval (FAISS)
        ↓
Candidate ECCNs
        ↓
LLM Decision (Constrained to Retrieved Context)
        ↓
Final ECCN
```

## Architecture & Technology Stack

- **Embeddings:** BAAI/bge-base-en-v1.5 – Semantic retrieval over regulatory text.
- **Vector Store:** FAISS – Efficient similarity-based search.
- **LLM:** Gemini 2.5 Flash – Decision-making layer with constrained reasoning.
- **API:** FastAPI – REST API interface.
- **Evaluation:** Recall@K-focused synthetic evaluation.
- **Language:** Python.

## Why This Approach?

ECCN definitions are:

- Highly granular.
- Semantically overlapping.
- Risk-sensitive, where unsupported classifications can lead to serious consequences.

A conventional classifier or an unrestricted LLM may produce unreliable results. This system first narrows down the search space through semantic retrieval and then restricts the LLM's decision-making to the retrieved regulatory candidates.

## Key Design Decisions

### 1. Leaf-Only ECCN Indexing

Only final (leaf-level) ECCN nodes are included in the vector index.

- Reduces semantic noise.
- Prevents irrelevant parent-level classifications from dominating retrieval results.

### 2. Retrieval First, Reasoning Second

The LLM does not process the entire ECCN dataset. Instead, it evaluates only the Top-K candidates retrieved through FAISS.

### 3. Real-Time Prompt Constraints (No Fine-Tuning)

Rather than fine-tuning the language model, the system uses strict prompt instructions to guide its decisions.

- Enforces constrained outputs.
- Reduces the risk of hallucinated ECCN codes.
- Makes the classification process easier to audit and iterate.

## Challenges & Solutions

| Challenge | Solution |
|---|---|
| Semantic overlap between ECCNs | Dense embeddings with FAISS-based retrieval of relevant candidates. |
| Parent/non-terminal ECCNs appearing in results | Indexed only leaf-level ECCN nodes. |
| Embeddings underperforming on regulatory text | Switched to BGE embeddings optimized for semantic retrieval. |
| LLM hallucination risk | Retrieval-constrained prompts with strict output formatting. |
| Absence of a labeled product dataset | Generated a synthetic evaluation dataset through LLM-based paraphrasing. |

## Evaluation Summary

| Metric | Baseline | Final |
|---|---:|---:|
| Recall@5 | ~0.65 | 0.865 |
| Exact Match | Low | Low |
| Parent Match | Low | Improved |

Recall@K was prioritized over exact-match accuracy because retrieval quality is a critical component of a RAG-based classification system.

## Running the Project Locally

### 1. Clone the Repository

```bash
git clone <repo-url>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```powershell
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project directory:

```env
GEMINI_API_KEY=your_api_key_here
```

## Building the Index

The FAISS index is generated locally and is not committed to GitHub.

Run:

```bash
python app.py
```

This process:

- Loads the ECCN dataset.
- Generates embeddings.
- Builds the FAISS index.
- Creates the required metadata files.

## Starting the API

Run the following command:

```bash
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

### API Documentation

Once the server starts, access:

```text
http://localhost:8000/docs
```

## Example API Request

**Endpoint:** `POST /classify`

**Request:**

```json
{
  "product_text": "Weapon-mounted holographic optical sight"
}
```

**Example Response:**

```json
{
  "predicted_ecn": "0A504.B",
  "reason": "The description directly matches holographic weapon sighting systems.",
  "retrieved_candidates": [
    "0A504.B",
    "0A504.C",
    "0A504.D"
  ]
}
```

## How to Reuse This Architecture

The same approach can be adapted to other domains by:

1. Replacing the ECCN dataset with the relevant domain-specific taxonomy.
2. Embedding only final decision-level nodes.
3. Tuning retrieval parameters such as Top-K and embedding models.
4. Restricting LLM decisions to retrieved candidates.
5. Evaluating retrieval performance using Recall@K rather than relying only on classification accuracy.

This architecture can be applied to:

- Regulatory classification.
- Product taxonomy mapping.
- Legal and compliance search.
- Controlled decision-making systems.

## Trade-Offs & Future Improvements

- **Hierarchy-Aware Scoring:** Improve consistency across parent-child classification relationships.
- **Confidence Calibration:** Improve the reliability of model confidence estimates.
- **Active Learning:** Use low-confidence predictions to identify areas requiring improvement.
- **Hybrid Rule + Semantic Filtering:** Combine rule-based filtering with semantic retrieval.

## Final Note

This project emphasizes robust system design over shortcut-based accuracy. Its primary focus is on explainability, safety, and reproducibility — important considerations when applying AI to real-world compliance workflows.

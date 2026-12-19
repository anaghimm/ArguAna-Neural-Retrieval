# Knowledge-Enhanced Neural Retrieval of Counter-Arguments

### Environmental Sustainability Case Study using ArguAna

## Project Overview

This project investigates lexical, knowledge-enhanced, and neural information retrieval methods for identifying counter-arguments in the ArguAna dataset.

The study focuses on environmental sustainability, including climate change, energy, biodiversity, pollution, and sustainable resource management.

## Dataset

- **Corpus:** 8,674 documents
- **Queries:** 1,406
- **Environmental subset:** 29 manually validated queries
- **Evaluable environmental queries:** 28

One environmental query has a relevant document missing from the corpus.

## Methodology

Six retrieval approaches were implemented and compared:

1. **BM25:** Traditional lexical retrieval.
2. **BM25 + Thesaurus:** BM25 with environmental synonym expansion.
3. **MiniLM:** Pretrained neural semantic retrieval.
4. **MiniLM + Thesaurus:** Neural retrieval with expanded queries.
5. **Fine-Tuned MiniLM:** MiniLM adapted using argument–counter-argument pairs.
6. **Fine-Tuned MiniLM + Thesaurus:** Combining fine-tuning and knowledge expansion.

The environmental thesaurus contains 30 concepts across five thematic categories.

## Experimental Results

Evaluation on 29 environmental queries:

| Model | MAP@100 | nDCG@10 |
|---|---:|---:|
| BM25 | 0.4600 | 0.5223 |
| BM25 + Thesaurus | 0.4574 | 0.5386 |
| MiniLM | 0.5114 | 0.5815 |
| MiniLM + Thesaurus | 0.5006 | 0.5731 |
| **Fine-Tuned MiniLM** | **0.5307** | **0.5957** |
| Fine-Tuned MiniLM + Thesaurus | 0.5140 | 0.5837 |

## Key Findings

Fine-tuned MiniLM achieved the highest retrieval effectiveness among the evaluated approaches.

Knowledge-based query expansion produced mixed results for BM25 and did not improve neural retrieval.

These findings suggest that task-specific neural adaptation is promising for counter-argument retrieval, while simple synonym expansion has limitations.

Results remain exploratory because of the small environmental evaluation subset.

## Project Structure

```text
ARGUANA_PROJECT/
├── Data/           # Original ArguAna data
├── Notebooks/      # Analysis and experiments
├── thesaurus/      # Environmental knowledge base
├── results/        # Retrieval and evaluation results
├── Models/         # Local models (not tracked by Git)
├── requirements.txt
└── README.md
```

## Local Setup

Requirements: Python, VS Code, and the Python/Jupyter extensions.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open the notebooks with the `.venv` Python kernel and execute them in experimental order.

Pretrained models are downloaded automatically when required. Fine-tuned model files are stored locally.

## Limitations

- Only 29 environmental queries were evaluated.
- Fine-tuning used a CPU-friendly subset of 512 training pairs.
- The pretrained semantic encoder was not originally designed specifically for argumentative opposition.
- Statistical significance of the observed improvements has not been established.


# ArguAna project — Windows / VS Code local version

## What changed
- All three notebooks included in the uploaded ZIP now use **local project-relative paths**. Google Drive mounting and `/content` paths were removed from executable cells.
- Notebook 02 writes PyTerrier's **index to `Models/arguana_index/`** and results directly to `results/`. The historical Colab recovery cell was replaced by a local file-presence check.
- Notebook 03 preserves the **existing, manually validated `environmental_review.csv`** instead of overwriting it with an empty review table.
- **The original Notebook 04 was missing from the ZIP.** `Notebooks/Environmental_Thesaurus.ipynb` is a **local reconstruction from the saved thésaurus JSON, CSV files and official qrels**. Its synonym expansion is checked against all 29 previously saved expanded queries, and its evaluation is checked against the saved 28-query scores. It is not a verbatim copy of the absent notebook.
- A new `Notebooks/MiniLM_Neural_Retrieval.ipynb` compares pretrained MiniLM and MiniLM + Thesaurus with the two existing BM25 runs. Its outputs are **not yet computed**.
- No provided `Data/`, `results/`, or `thesaurus/` files were modified by this conversion.

## 1. Prerequisites
- Windows 64-bit, **Python 3.11** recommended, VS Code with **Python** and **Jupyter** extensions.
- Internet connection for one-time Python package/model downloads.
- For **Notebook 02 only (PyTerrier):** Install a Java JDK (17 or 21), and ensure `java -version` works in the VS Code terminal. First indexing may also download Terrier jars. Notebook 04 and 05 do not use Java or PyTerrier.
- MiniLM supports CPU and CUDA GPUs. A GPU is optional; CPU can be noticeably slower when creating document embeddings.

## 2. Set up from the project root
In **PowerShell**, open the folder `ARGUANA_PROJECT` in VS Code and run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name arguana-local --display-name "Python (ArguAna local)"
```

If `py -3.11` is unavailable, install Python 3.11 or substitute a suitable installed Python version and create the venv. The PyTerrier installation can require compatible Python and Java versions.

Select **Python (ArguAna local)** as the kernel in each notebook. Make sure the notebook's working directory is the project root or `Notebooks/` (the code automatically searches parent directories for `Data/corpus.jsonl`).

## 3. Recommended execution order
1. **Do not rerun earlier notebooks just to start Notebook 05.** All original CSV results are already included.
2. Open `Notebooks/Environmental_Thesaurus.ipynb` to verify the reconstructed analysis without reindexing.
3. Open `Notebooks/MiniLM_Neural_Retrieval.ipynb` and run its cells in order. First model download and document encoding require time; embeddings are cached in `Models/` and reused.
4. Four-system evaluation CSVs will be created in `results/minilm_evaluation_29.csv` and `results/minilm_evaluation_28.csv`.
5. If you later rerun Notebook 02, be aware that it **overwrites baseline CSVs** with the historical full-data, unfiltered evaluation. The environmental comparisons in Notebook 04 and 05 use the self-match-filtered runs `bm25_original_env.csv` and `bm25_thesaurus_env.csv`.

## 4. Notes about the experiments
- The original ArguAna dataset is unchanged.
- Official qrels include one environmental query with a relevant document not in the corpus. Evaluate on all 29 and separately report the 28 answerable queries as a diagnostic.
- BM25 and thesaurus results are from the previous Colab experiments; they were not regenerated during the conversion.
- The MiniLM notebook uses **pretrained** sentence embeddings, not a model trained on ArguAna. It does not claim to detect argumentative disagreement explicitly.
- MiniLM may truncate long arguments to its maximum token length. That should be documented in the report.

## 5. Project folders
`Data/`: original corpus, queries and qrels. `Notebooks/`: analysis and experiments. `results/`: historical and new rankings/evaluations. `thesaurus/`: original environmental thesaurus JSON. `Models/`: local PyTerrier index and cached neural embeddings, generated only when corresponding notebooks run.

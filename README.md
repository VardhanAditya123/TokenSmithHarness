# TokenSmith Retrieval Benchmark

Benchmarks and compares retrieval strategies on the BuzzDB knowledge base using 27 test cases across grounding, reasoning, regression, and cross-domain domains.

## Quick Start

### Prerequisites
- Python 3.8+
- **TokenSmith repository** (sibling directory or added to `PYTHONPATH`)
  - Used for: Markdown chunking engine, chunk ID generation
  - Setup: `export PYTHONPATH="${PYTHONPATH}:../TokenSmith"` or clone as `../TokenSmith`
- Ollama running (for Langchain embeddings)
- Dependencies: `pip install -r requirements.txt`

### Run Benchmark
```bash
# Ensure TokenSmith is accessible
export PYTHONPATH="${PYTHONPATH}:../TokenSmith"

# Run the benchmark
python compare_on_buzzdb.py
```

Results are saved to `results/buzzdb_comparison.json`.

## Repository Structure

```
tokensmith-benchmark/
├── README.md                        # This file
├── QUALITATIVE_ANALYSIS.md         # Failure analysis & why systems fail
├── QUANTITATIVE_ANALYSIS.md        # Metrics table & 27-case results
├── comparison.md                    # Raw comparison notes
├── compare_on_buzzdb.py            # Main benchmark script
├── requirements.txt                # Python dependencies
├── results/
│   └── buzzdb_comparison.json      # Test results (auto-generated)
└── systems/
    ├── base.py                     # Base QA system interface
    ├── raw_model.py                # Raw LLM (no retrieval)
    ├── standard_rag.py             # BM25 keyword retrieval
    └── langchain_ensemble.py       # Vector + BM25 hybrid
```

## How the Harness Works

### 4 Retrieval Strategies

| Strategy | Method | Architecture |
|----------|--------|--------------|
| **Base** | No retrieval | LLM only |
| **RAG** | BM25 keyword search | Lexical indexing |
| **Langchain** | Vector + BM25 hybrid | Nomic embeddings + FAISS |
| **TokenSmith** | Native FAISS indexing | Reference implementation |

### Benchmark Flow

1. **Load chunks** — TokenSmith parser chunks the BuzzDB markdown (same chunks for all systems)
2. **Run retrievers** — Each system retrieves chunks for 27 queries
3. **Evaluate** — Check if retrieved chunks match expected chunks
4. **Report** — Save results with matched count, retrieved chunk IDs, and pass/fail status

### How TokenSmith is Run

TokenSmith is used as the **reference baseline and chunking engine** for all systems:

```python
# Import TokenSmith engine
from tokensmith_core.engine import TokenSmithEngine
engine = TokenSmithEngine()

# 1. Load BuzzDB fixture using TokenSmith's parser
chunks = engine.chunk_tokensmith_markdown(fixture_text)
# Result: 206+ chunks with consistent IDs (ch13.022, ch05.084, etc.)

# 2. All systems retrieve from the same chunks
# - Base: No retrieval (LLM only)
# - RAG: BM25 keyword search on chunk text
# - Langchain: Vector embeddings (Nomic) + BM25 hybrid
# - TokenSmith: Native FAISS vector search on embeddings

# 3. Query retrieval (each strategy finds top-k chunks)
retrieved = retrieval_strategy.retrieve(query, top_k=8)

# 4. Evaluate against expected chunks
matched = count_expected_chunks_in_retrieved(retrieved, expected_ids)
passed = matched >= min_expected_hits
```

**Key Design:** TokenSmith's chunking engine (`chunk_tokensmith_markdown()`) produces the **canonical chunk boundaries and IDs** used by all systems. This ensures fair comparison — only the retrieval algorithm differs, not the chunk definitions.

## Test Suites

The 27 test cases span 4 domains:

| Suite | Focus | Cases |
|-------|-------|-------|
| **Grounding** | Exact chunk retrieval & factual accuracy | 6 |
| **Reasoning** | Understanding concepts & relationships | 6 |
| **Regression** | Implementation details & code patterns | 6 |
| **Cross-Domain** | Knowledge transfer & abstract concepts | 9 |

## Results

```
Test Cases:  27 total (Grounding + Reasoning + Regression + Cross-Domain)
└── RAG:        23 passed (85.2%)
└── Langchain:  26 passed (96.3%) ← Hybrid vector+BM25
└── TokenSmith: 27 passed (100%)  ← Reference FAISS
```

**Single Failure:** Langchain misses implementation-level specificity on `aggregation_grouping` (Reasoning suite) — needs ch13.028, ch13.052.

## Read the Analysis

- **[QUALITATIVE_ANALYSIS.md](QUALITATIVE_ANALYSIS.md)** — Why failures happen with actual chunk details
- **[QUANTITATIVE_ANALYSIS.md](QUANTITATIVE_ANALYSIS.md)** — Metrics, tables, 27-case pass/fail matrix

## Configuration

Edit `configs/model.yaml` to adjust:
- Embedding model (default: `nomic-embed-text:latest`)
- LLM model for generation
- Ollama host/port
- Retrieval top-k and weights

## Production Recommendation

**Target: Langchain Hybrid (96.3%)**
- Cross-platform, framework-agnostic
- Good balance of precision and performance
- 4% gap to TokenSmith is edge case in implementation specificity

Avoid keyword-only RAG (85.2%) for technical Q&A.

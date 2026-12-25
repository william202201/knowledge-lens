[中文](README.md) | **English**

# Knowledge Lens

An inspectable local RAG application where every retrieval step and evidence span can be verified. It combines bilingual (Chinese/English) BM25 retrieval with optional OpenAI Responses API generation using strict JSON Schema citations.

[![CI](https://github.com/william202201/knowledge-lens/actions/workflows/ci.yml/badge.svg)](https://github.com/william202201/knowledge-lens/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)
![License](https://img.shields.io/badge/license-MIT-green)

![Application Screenshot](docs/demo.jpg)

*Personal learning and portfolio project built with AI-assisted development. `examples/docs` contains fictional demo documents; `examples/labor-law` contains 12 public Chinese labor statutes used for real-corpus retrieval evaluation.*

## Public Statute Corpus Evaluation

Retrieval quality was benchmarked offline on 12 Chinese labor statutes (~69,000 characters) and 50 colloquial evaluation questions across different chunking strategies and Top-k settings:

| Configuration | Clause Hit Rate @3 | Clause Hit Rate @5 |
| --- | ---: | ---: |
| Fixed-length 500 chars (default) | 69% | 84% |
| Article-aware 500 chars | 78% | 82% |
| Fixed-length 800 chars | 87% | 89% |
| **Article-aware 800 chars** | **87%** | **91%** |

**Clause Hit Rate** is stricter than document recall: a retrieved chunk must come from the right statute *and* contain the complete ground-truth evidence sentence without splitting it across chunk boundaries. Remaining misses stem primarily from lexical mismatch (e.g., asking about "shopping cards instead of wages" vs. statutory text "paid in currency"). Out of 5 out-of-scope questions, only 1 returned empty retrieval results. See [docs/labor-law-evaluation.md](docs/labor-law-evaluation.md) for the full 16-configuration sweep, error analysis, and token-cost trade-offs.

![Labor Law Q&A Screenshot](docs/labor-law-demo.jpg)

## Quick Start

Requires Python 3.11+ with **zero third-party runtime dependencies**. Clone the repository and run directly from the project root:

```bash
git clone https://github.com/william202201/knowledge-lens.git
cd knowledge-lens
python -m knowledge_lens ingest examples/docs
python -m knowledge_lens serve
```

Open http://127.0.0.1:8011 in your browser. Offline mode is enabled by default—no API key or model cost required. Click **"检索并回答" (Retrieve & Answer)** to test the pipeline.

## Key Features

- **Atomic SQLite Indexing:** Ingests UTF-8 Markdown and TXT files into a clean SQLite index.
- **Bilingual BM25 Retrieval:** Chinese bigram + English tokenization, BM25 ranking, and relative-score filtering.
- **Traceable Citations:** Stable chunk IDs, source filenames, and character offsets for direct evidence inspection.
- **Strict Grounding & Abstention:** Enforces a strict response schema and validates every citation ID against retrieved chunks; abstains when evidence is insufficient.
- **Two Chunking Strategies:** Sliding fixed-length windows (`fixed`) or heading/statute-aware splitting (`--strategy article`) so legal articles stay intact.
- **Dual Evaluation Suites:** 12 synthetic regression cases plus 50 questions over 12 public labor statutes, reporting document recall, clause hit rate, MRR, and out-of-scope abstention.

In **offline mode**, the app returns raw retrieved evidence excerpts without calling an LLM and abstains when no chunks match. In **live mode**, the question and retrieved evidence are sent to OpenAI using strict JSON Schema (`Structured Outputs`), and every cited ID is validated locally. Note that citation ID validation prevents fabricated IDs, **but does not guarantee semantic entailment for every sentence**.

## CLI Usage

```bash
python -m knowledge_lens ask "API 超过速率限制后应该怎么重试？"
python -m knowledge_lens evaluate

# Public labor law knowledge base
python -m knowledge_lens --db labor.sqlite3 ingest examples/labor-law --strategy article --chunk-size 800
python -m knowledge_lens --db labor.sqlite3 ask "试用期最长可以约定多久？"
python -m knowledge_lens --db labor.sqlite3 evaluate --cases examples/labor-law-eval.jsonl --k 5
python -m knowledge_lens --db labor.sqlite3 serve   # Launch web UI

# Reproduce the chunking and Top-k comparison table
python scripts/sweep_labor_law.py
```

Pass `--db /path/to/demo.sqlite3` before any subcommand to select a different SQLite database. The HTTP server binds strictly to localhost (`127.0.0.1`).

## Live Model Mode (OpenAI Responses API)

Set environment variables in the **server shell** (`.env.example` is for reference only; `.env` files are not auto-loaded):

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_MODEL="a-model-you-have-access-to"
python -m knowledge_lens serve --live
```

The selected model must support the Responses API and Structured Outputs. Never commit API keys to Git. Live mode sends user questions and retrieved excerpts to OpenAI and may incur API charges. Requests set `store=false` to disable server-side response storage (this is not equivalent to vendor-wide zero data retention). HTTP failures are not retried automatically to avoid duplicate charges.

API references: [Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) and [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs). Current verification covers offline execution and mocked API contract tests; **live OpenAI calls have not been verified with a real API key**.

## Testing & Design Docs

```bash
python -m unittest discover -s tests -v
```

All **20 unit and integration tests** pass locally on Python 3.13 (including loopback HTTP server tests). GitHub Actions runs on Python 3.11 and 3.13.

- [Architecture & Trade-offs](docs/architecture.md)
- [Verification Notes](docs/verification.md)
- [Walkthrough & Design Decisions](docs/walkthrough.md)

## Scope & Future Work

BM25 scores are recomputed in memory per query, which is suitable for small local document collections; embeddings, vector databases, rerankers, PDF/OCR, query caching, and multi-tenancy are intentionally out of scope. Relative-score filtering is a heuristic rather than a calibrated confidence score, and Chinese character bigrams are simpler than a dedicated Chinese word segmenter.

The built-in HTTP server is designed for local development only—it lacks authentication, rate limiting, and a production gateway. Prompt separation between instructions and untrusted evidence reduces but cannot eliminate prompt-injection risks. The UI renders model and document text as plain text, and the server validates `Host`, `Origin`, and JSON payload size.

Suggested next steps: add an independent held-out evaluation set, compare BM25 against dense retrieval, and introduce reranking plus claim-level faithfulness checks.

## License

MIT License. Reproducible bug reports and improvements are welcome.

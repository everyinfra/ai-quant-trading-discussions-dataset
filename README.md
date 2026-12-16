# AI Quantitative Trading Community Discussions Dataset

> Public quant-finance community discussions and comment threads on applying LLMs and AI to algorithmic trading — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-20,597-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`20,597` total rows, `4.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/ai-quant-trading-discussions-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `ai_quant_trading_discussions_dataset.parquet` | 20,597 | 4.14 MB | [Download Parquet](https://github.com/everyinfra/ai-quant-trading-discussions-dataset/rele |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `ai_quant_trading_discussions_dataset.parquet` | 20,597 | 4.14 MB | id, source, kind, author, created_at |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/ai-quant-trading-discussions-dataset/releases/download/v2026.12/ai_quant_trading_discussions_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("ai_quant_trading_discussions_dataset.parquet")
```

## Schema Preview (`ai_quant_trading_discussions_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `id` | `VARCHAR` |
| `source` | `VARCHAR` |
| `kind` | `VARCHAR` |
| `author` | `VARCHAR` |
| `created_at` | `TIMESTAMP WITH TIME ZONE` |
| `title` | `VARCHAR` |
| `story_id` | `VARCHAR` |
| `parent_id` | `VARCHAR` |
| `url` | `VARCHAR` |
| `story_url` | `VARCHAR` |
| `query` | `VARCHAR` |
| `text` | `VARCHAR` |
| `raw_html` | `VARCHAR` |
| `subreddit` | `VARCHAR` |
| `score` | `DOUBLE` |
| `num_comments` | `BIGINT` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-aiquant-b&utm_source=github&utm_medium=dataset&utm_campaign=ai-quant-trading-discussions-dataset) — Stream live retail sentiment, quant threads, and financial news across Reddit, X, and 121 platforms.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/ai-quant-discussions and original public open records) and enriched with reproducible refresh tooling._

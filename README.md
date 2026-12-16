# Nature & Nature-Portfolio Journals Bibliography Dataset (789K+ Articles)

> Comprehensive bibliography across 69 Nature and Nature-branded journals (789,101 articles) packaged in ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-694,541-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`694,541` total rows, `34.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/nature-journals-bibliography-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `nature_journals_bibliography_dataset.parquet` | 694,541 | 34.93 MB | [Download Parquet](https://github.com/open-data-benchmarks/nature-journals-bibliography-da |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `nature_journals_bibliography_dataset.parquet` | 694,541 | 34.93 MB | publication_date, publication_year, journal, series, title |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/nature-journals-bibliography-dataset/releases/download/v2026.12/nature_journals_bibliography_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("nature_journals_bibliography_dataset.parquet")
```

## Schema Preview (`nature_journals_bibliography_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `publication_date` | `VARCHAR` |
| `publication_year` | `VARCHAR` |
| `journal` | `VARCHAR` |
| `series` | `VARCHAR` |
| `title` | `VARCHAR` |
| `authors` | `VARCHAR` |
| `author_count` | `VARCHAR` |
| `doi` | `VARCHAR` |
| `article_url` | `VARCHAR` |
| `volume` | `VARCHAR` |
| `issue` | `VARCHAR` |
| `pages` | `VARCHAR` |
| `abstract` | `VARCHAR` |
| `column13` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-nature-d&utm_source=github&utm_medium=dataset&utm_campaign=nature-journals-bibliography-dataset) for structured `scholar` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/nature-journals and original public open records) and enriched with reproducible refresh tooling._

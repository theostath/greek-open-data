# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Dense retrieval is exact** (ADR-0010). The dense leg searches e5-large vectors stored in
  `catalog.sqlite` exhaustively instead of through Chroma's HNSW index, which returned only
  71% of the true top-10 on real queries. Golden-set MRR rises from 0.544 to **0.700**, R@1
  from 12/26 to 15/26, R@10 from 18/26 to 24/26, at ~1.5 ms per search. Ties between the
  1,380 datasets that share their text resolve by dataset id, so the same question always
  cites the same dataset.
- `/healthz` reports the loaded index beside the stored one and degrades when they differ:
  **restart `pythia-dev` after `make index`.**
- **The web interface is reorganised around the answer, its source and what to do next** (#42).
  - **Navigation:** a compact masthead with Ask · Browse · Track record.
  - **Results:** every result opens with its outcome (Answered / Partial answer / Not answered)
    and the question restated. The order is claim → limits → source → figures → chart, and the
    source panel is headed by the dataset, with readable UTC dates.
  - **Waiting:** shows three steps instead of a spinner.
  - **Refusals and errors:** every refusal offers Rephrase or Browse by publisher, and failed or
    expired results offer Ask again.
  - **Browse:** gets jump links and an accent-insensitive publisher filter.
  - **Results can be shared:** each one has a link (kept for 15 minutes) and a Copy citation
    button.

### Added

- `make eval-planner` (`run_eval --planner`): an end-to-end gate on the 26 golden questions and
  8 new negative ones, counting a wrong dataset whether the planner matched it or called it
  unsupported. It exits non-zero on a wrong match, a degraded plan, or an unreachable LLM.

### Fixed

- **A Greek answer no longer shows English limits** (#35). `bind.py` now emits note codes and
  `answer.py` words them in the answer's language, the names of the filters included. So is the
  refusal of a table that is too large. The note on a table with too many measure columns now
  says that not all of them are shown, instead of promising that they are.
- **`/stats` bars drew at full width whatever their value**, because the strict CSP
  (`style-src 'self'`) dropped their inline `style="width:N%"`. They are now SVG rects, and a
  test fails on any inline `style` or `<style>` in a template. The `<style>` htmx injects is
  also disabled, which removes a CSP console error on every page.

### Removed

- **`chromadb`**, and `data/chroma/` with it. **Upgrading:** stop the server, then copy the
  existing vectors across once with
  `uv run --with chromadb==1.5.9 python scripts/migrate_chroma_vectors.py`. `make index`
  refuses a full ~98-minute re-embed while `data/chroma/` still exists unless given `--force`.

## [0.1.0] — 2026-08-17

First tagged release. The pipeline runs end to end, on a laptop, with no API keys: a question
in Greek, Greeklish or English becomes a grounded, cited answer with a chart — or an honest
refusal.

### Added

- **Ingestion** — harvests the CKAN 2.11.3 catalogue into SQLite: 21,806 datasets and 106,678
  resources, each carrying `last_updated`.
- **Retrieval** — hybrid search over a Chroma dense index (`multilingual-e5-large`) and SQLite
  FTS5/BM25, fused with RRF (ADR-0001). Greeklish→Greek transliteration (ADR-0005). An opt-in
  cross-encoder reranker, shipped **off** on measured latency (ADR-0002).
- **Planning** — `make_plan()` turns a question into a typed `QueryPlan`, choosing the dataset
  and a CSV/JSON resource deterministically. The LLM contributes a relevance verdict, nothing
  more. Local Qwen via Ollama (ADR-0004).
- **Access** — `fetch_resource()` returns a typed `TableData` via the CKAN DataStore or a file
  download, with scheme/host/IP policy, manual redirect limits, magic-byte format detection,
  Greek codec sniffing and a TTL cache. `complete` has no default and is validated against
  `incomplete_reason` (ADR-0006).
- **Synthesis** — a grounded `Answer` with facts, prose, an Apache ECharts option and a
  mandatory provenance footer (ADR-0007, ADR-0009). Every figure is computed in Python; the
  model receives opaque placeholders and never sees the table.
- **Interface** — one FastAPI process serving Jinja2 + HTMX (ADR-0008): `uv run pythia-dev`.
  Includes `/explore` for deterministic catalogue browsing and `/stats` for outcome mix.
  Origin checking, CSP, vendored and hash-asserted assets, measured WCAG contrast.
- **Apache-2.0 licence**, with the constraint that every dependency and vendored asset must
  carry a compatible grant.

### Fixed

- Caveat-carrying answers no longer lose the model's prose. The limitation is appended by the
  program rather than requested from the model, so its presence does not depend on compliance
  (#33).
- The claim guard now refuses narrations that assert the data is whole when it is not. It
  previously tested omission and never contradiction.
- A numeric dimension label — a year — can now be cited. `allowed_tokens` was built only from
  fact values, so `render_template` could print "2016: 753" while the same sentence from the
  model was rejected, silently degrading every year-dimensioned question.
- Superlatives are licensed by direction: the largest categories are known by construction,
  the smallest live in the omitted tail (#30).
- A temporal axis is never reordered by magnitude.

### Known limitations

- **Retrieval is the ceiling.** R@1 is 0.46 on a 26-question golden set; the set is too small
  for confident comparison and expanding it is the next priority (#13).
- **Multi-series tables produce no facts**, so those questions render the deterministic
  template rather than model prose.
- **Three caveat strings in `bind.py` are English-only** and can appear in a Greek answer.
- **Latency is dominated by the local model** — 25–130 s per question on CPU.
- Datasets published only as PDF or spreadsheet are out of scope; 24.4% of the catalogue has a
  CSV or JSON resource.

### Metrics at this tag

Retrieval, 26 golden questions, e5-large, reranker off, Greeklish normalization on:

| Slice | n | MRR | R@1 | R@5 | R@10 |
| --- | --- | --- | --- | --- | --- |
| overall | 26 | 0.544 | 0.46 | 0.62 | 0.69 |
| el | 12 | 0.595 | 0.50 | 0.67 | 0.83 |
| en | 7 | 0.571 | 0.43 | 0.71 | 0.71 |
| greeklish | 7 | 0.429 | 0.43 | 0.43 | 0.43 |

Corpus snapshot harvested 2026-07-29. Suite: 600 tests, green on Python 3.11 and 3.12.

[0.1.0]: https://github.com/theostath/greek-open-data/releases/tag/v0.1.0

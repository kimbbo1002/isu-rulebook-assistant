# isu-rulebook-assistant

A version-aware Retrieval-Augmented Generation (RAG) engine built for navigating International Skating Union (ISU) figure skating regulations. Answers are grounded in verbatim rule text with exact document, rule number, page, and bounding-box citations.

## ⚠️ Non-Affiliation Disclaimer
This project is **not affiliated with, endorsed by, or sponsored by the International Skating Union**. "ISU" and related marks belong to their respective owners.

Official interpretation of ISU regulations rests **solely with ISU Technical Committees and appointed officials**. This software is a search and cross-reference aid. It is **not** and authoritative ruling engine and must not be used as the basis for competitive decisions.

Source PDFs are not redistributed by this repository. Users must obtain documents from official ISU channels.

## Status

Phase 1 - corpus and parsing foundation

## Setup
```bash
uv sync --extra dev
uv run isu-rag corpus validate
```

## Layout
| Path | Contents |
|------|----------|
| `data/manifest.yaml` | Corpus registry (committed) |
| `data/raw/` | Original ISU PDFs (gitignored - fetch yourself) |
| `data/derived/` | Parsed chunks and indices (gitignored, rebuildable) |
| `src/isu_rag/` | Library code |
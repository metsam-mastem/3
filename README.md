# EKTA Universal Knowledge Atlas

**Version:** 0.2.0 · **Language:** Persian-first, bilingual terminology · **Status:** Initial corpus build

This repository is the curated, source-traceable knowledge atlas derived from five user-provided archives. It separates original source material, extracted text, thematic synthesis, and quality evidence.

## Corpus inventory
- 78 HTML files
- 288 log/dump files
- 182 Markdown files
- 40 OTHdoc files (including one XLSX)
- 95 PDF files
- **683 actual files total** (directory entries excluded)

## Structure
- `00_GOVERNANCE/`: scope, methods, status vocabulary
- `01_ATLAS/`: navigation and topical index
- `02_BOOKS/`: thematic authored volumes
- `03_KNOWLEDGE_FOREST/`: source-linked topic tree
- `04_SOURCE_CATALOGS/`: manifests and extraction reports
- `05_EXTRACTED_TEXT/`: extracted text corpus
- `06_RAW_ARCHIVES/`: original ZIP archives, preserved byte-for-byte in the local package
- `07_TOOLS/`: offline search utilities
- `08_QA/`: limitations and quality record

## Evidence policy
EXTRACTED is not VERIFIED. INDEXED is not READ IN FULL. A synthesis is not a substitute for its source. Preserve provenance and label uncertainty. See `08_QA/QA_REPORT.md`.

## Local use
Run:
```bash
python 07_TOOLS/search_atlas.py "search phrase"
```

The GitHub repository currently contains the curated documentation layer, six initial authored volumes, the knowledge forest, and governance/QA records. The complete 211 MB offline package (raw ZIPs, extracted text, catalogs and tools) is distributed separately because the PDF source archive alone exceeds the normal single-file GitHub limit. The full offline package, including the original ZIPs and extracted corpus, is distributed separately as `EKTA_Knowledge_Atlas_v0.2.zip`.

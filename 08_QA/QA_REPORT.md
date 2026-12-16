# Quality report — v0.2

## Confirmed processing
- 683 actual files enumerated across five archives.
- 182 Markdown files extracted.
- 78 HTML files statically inspected for title, headings, visible text and scripts.
- 95 PDF files processed with pdftotext; 75 yielded usable text and 20 are nearly textless/likely image-heavy and need OCR or visual review.
- 39 OTHdoc text files extracted and one spreadsheet converted to text.
- 288 logs inventoried with initial samples; original log data remains in the raw archive.
- Original ZIP files are preserved unchanged in the offline package.

## Not yet complete
- OCR and visual review for scanned/image-heavy PDFs.
- Browser execution, dependency mapping and security testing for HTML applications.
- Full log event correlation and root-cause analysis.
- Semantic duplicate detection and version conflict adjudication.
- Third-party license and provenance audit.
- Line-by-line scholarly editing and cross-source claim verification.

Status vocabulary: EXTRACTED, INDEXED, SYNTHESIZED, REVIEWED, VERIFIED, BLOCKED. Never promote a status without evidence.

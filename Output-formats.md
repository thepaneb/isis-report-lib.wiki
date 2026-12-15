# Output formats

## PDF - `generate_pdf` / `agenerate_pdf`

Needs the `[pdf]` extra (`pip install "isis-report-lib[pdf]"`) and Chromium
(`playwright install chromium`; reinstall it after upgrading `playwright`).

```python
generate_pdf(payload, pdf_options={
    "format": "A4",                                   # or via meta.page
    "margin": {"top": ".2in", "bottom": ".5in"},
    "header_template": "<div>My header</div>",        # CLI: --header-template FILE
    "footer_template": "<div>...</div>",               # CLI: --footer-template FILE
    "outline": True,                                  # clickable PDF outline
    "tagged": True,                                   # accessible tagged PDF
    "pdf_ua": True,                                   # PDF/UA markers (Chromium only)
    "pdf_ua2": True,                                  # PDF/UA-2 repairs (PDF 2.0)
    "pdf_a": "4f",                                    # PDF/A-1a/1b/2a/2b/2u/3a/3b/3u/4/4e/4f + ICC output intent
    "attachments": [{"name": "data.csv", "data": b"a,b\n"}],
    "encryption": {"user_password": "...", "owner_password": "...", "permissions": {"copy": False}},
    "metadata": {"keywords": "finance,q1"},           # Info overrides
    "prefer_css_page_size": False,
})
```

`pdf_ua=True` writes Info/XMP, `/Lang`, `/MarkInfo`, `/ViewerPreferences` and
`pdfuaid:part=1`, forces tagged output and disables the untagged header/footer.
`pdf_ua2=True` writes `pdfuaid:part=2`/`rev=2024` on PDF 2.0 and repairs the
structure tree (namespace, content items, table rows, `/Alt`, structure
destinations); it combines with PDF/A-4.
`pdf_a="1a"`/`"1b"`/`"2a"`/`"2b"`/`"2u"`/`"3a"`/`"3b"`/`"3u"`/`"4"`/`"4e"`/`"4f"` adds the sRGB ICC output intent and
`pdfaid` XMP; `attachments` embeds files (PDF/A-3 and 4e allow, PDF/A-1 and 2
reject, PDF/A-4f requires one; PDF/A-4 base rejects arbitrary embedded files).
PDF/A-1 is PDF 1.4 with CIDSet streams and no Info dictionary; all PDF/A-4
variants use PDF 2.0 and omit the Info dictionary. These are
markers, not a certification; validate with veraPDF. `metadata` accepts
`title`, `author`, `subject`, `keywords`, `language` and `creator`.
`encryption={"user_password": ..., "owner_password": ..., "permissions": {...}}`
uses AES-256; passwords come only from `pdf_options` and are never logged. Use
a distinct `owner_password` when permissions matter. It cannot be combined with
PDF/A or PDF/UA; sign after generating the encrypted bytes.
`audit_pdf_fonts(pdf_bytes)` reports each font and whether it is embedded.
Encrypted PDFs are read with `decrypt_pdf(pdf_bytes, password)` (returns an
unprotected copy) or `audit_pdf_fonts(pdf_bytes, password=...)`; a wrong or
missing password raises a generic `ValueError` that never echoes it.
`verify_pdf` needs no password because the seal is appended in clear text.

The sync API opens/closes the browser per call; the async API reuses a shared pool.

An experimental no-browser backend is available with the `[weasyprint]` extra:
`pdf_options={"backend": "weasyprint"}` or `ISIS_REPORT_PDF_BACKEND=weasyprint`.
It supports `format`, `landscape`, `margin`, `width`/`height`, `tagged`
(WeasyPrint 66+) and `outline`; it rejects `page_ranges`, `scale`, `timeout`,
header/footer templates, `debug_dir`, `allowed_hosts` and right-to-left
documents, and blocks external URLs (data URIs only). Chromium remains the
default. Text and visual parity snapshots are in ADR-0001
(`scripts/compare_pdf_backends.py`, `compare_pdf_visuals.py`); the remaining
gaps are the footer timestamp and a small cumulative vertical flow offset.

## XLSX — `generate_xlsx` / `agenerate_xlsx`

Needs `pip install isis-report-lib[xlsx]`. One sheet per detail table (context columns repeated, analyzable), native Excel numbers with formats, bold total rows, repeated header rows on print, frozen panes, autofilters, and a `Summary` sheet.

## CSV — `generate_csv` / `agenerate_csv`

Locale-formatted values, `# table:` / `# summary` sections. Options: `delimiter=";"`, `bom=True` (UTF-8 BOM for Excel). CLI: `--delimiter`, `--bom`.

## HTML - `render_html` / `arender_html`

Intermediate output, no browser needed. Useful for preview, debugging and email
pipelines. `inline_css=True` inlines CSS for email clients.

## Text - `render_text` / `arender_text`

Visible-only, sanitized plain text wrapped in `REPORT DATA` delimiters, for
LLM/RAG input. `render_text_from_toon` and `arender_text_from_toon` accept
`.toon`; no browser is needed. Hidden fields, `visible_when` columns and
conditional sections stay out, matching the document. The CLI exposes it with
`--format text` or a `.txt` output (on `generate` or `render`).

## CLI one-liner

```bash
isis-report generate input.toon -o report.pdf   # or .xlsx .csv .html .txt
isis-report generate input.toon --format text    # explicit
```

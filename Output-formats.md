# Output formats

## PDF — `generate_pdf` / `agenerate_pdf`

Needs Chromium (`playwright install chromium`; reinstall it after upgrading `playwright`).

```python
generate_pdf(payload, pdf_options={
    "format": "A4",                                   # or via meta.page
    "margin": {"top": ".2in", "bottom": ".5in"},
    "header_template": "<div>My header</div>",        # CLI: --header-template FILE
    "footer_template": "<div>...</div>",               # CLI: --footer-template FILE
    "outline": True,                                  # clickable PDF outline
    "tagged": True,                                   # accessible tagged PDF
    "prefer_css_page_size": False,
})
```

The sync API opens/closes the browser per call; the async API reuses a shared pool.

## XLSX — `generate_xlsx` / `agenerate_xlsx`

Needs `pip install isis-report-lib[xlsx]`. One sheet per detail table (context columns repeated, analyzable), native Excel numbers with formats, bold total rows, repeated header rows on print, frozen panes, autofilters, and a `Summary` sheet.

## CSV — `generate_csv` / `agenerate_csv`

Locale-formatted values, `# table:` / `# summary` sections. Options: `delimiter=";"`, `bom=True` (UTF-8 BOM for Excel). CLI: `--delimiter`, `--bom`.

## HTML — `render_html` / `arender_html`

Intermediate output, no browser needed. Useful for preview, debugging and email pipelines.

## CLI one-liner

```bash
isis-report generate input.toon -o report.pdf   # or .xlsx .csv .html
isis-report generate input.toon --format xlsx    # explicit
```

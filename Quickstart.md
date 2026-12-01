# Quickstart

For PDF, install the extra and the browser first:

```bash
pip install "isis-report-lib[pdf]"
playwright install chromium
```

HTML, CSV and text need only the base package; XLSX uses the `[xlsx]` extra and
does not need a browser.

## From a dict (sync)

```python
from isis_report_lib import generate_pdf, render_html

payload = {
    "meta": {"title": "Sales Order", "sub_title": "2024", "mode": "exact"},
    "layout": {
        "company": {"label": "Company", "format_mask": "str", "alignment": "left"},
        "orders": {
            "order": {"label": "Code", "format_mask": "int", "alignment": "right"},
            "total": {"label": "Total", "format_mask": "float", "alignment": "right"},
        },
    },
    "data": [{"company": "ACME", "orders": [{"order": 750, "total": 4000}]}],
}

open("report.pdf", "wb").write(generate_pdf(payload))
print(render_html(payload)[:60])  # intermediate HTML, no browser needed
```

## Async

```python
from isis_report_lib import agenerate_pdf

pdf = await agenerate_pdf(payload)
```

The sync API opens/closes the browser per call (no leaked processes); the async API reuses a shared pool.

## From `.toon`

```python
from isis_report_lib import generate_pdf_from_toon

toon = open("order.toon", encoding="utf-8").read()
open("report.pdf", "wb").write(generate_pdf_from_toon(toon))
```

## From the CLI

```bash
isis-report generate order.toon -o report.pdf
isis-report generate order.toon -o report.xlsx
isis-report render order.toon -o report.html
```

Next: [[Payload format|Payload-format]].

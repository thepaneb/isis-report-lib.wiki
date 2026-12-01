# isis-report-lib Wiki

Python library for tabular PDF reports with hierarchical layouts (Jinja2 + Playwright), plus XLSX, CSV and HTML output.

```bash
pip install "isis-report-lib[pdf]"
playwright install chromium   # required for PDF output
```

HTML, CSV and text need only the base package; XLSX uses the `[xlsx]` extra
(no browser). Requires Python 3.11+.

```python
from isis_report_lib import generate_pdf

pdf = generate_pdf({
    "meta": {"title": "Sales Order", "locale": "en-US"},
    "layout": {
        "company": {"label": "Company", "format_mask": "str", "alignment": "left"},
        "orders": {
            "order": {"label": "Code", "format_mask": "int", "alignment": "right"},
            "total": {"label": "Total", "format_mask": "float", "alignment": "right", "aggregate": "sum"},
        },
    },
    "data": [{"company": "ACME", "orders": [{"order": 750, "total": 4000}]}],
})
open("report.pdf", "wb").write(pdf)
```

Start with [[Installation]] then [[Quickstart]], or jump to a topic in the sidebar.

> Full reference lives on the [docs site](https://thepaneb.github.io/isis-report-lib/) (searchable): [user guide](https://thepaneb.github.io/isis-report-lib/guide/), [standards](https://thepaneb.github.io/isis-report-lib/STANDARDS/), [security model](https://thepaneb.github.io/isis-report-lib/ASVS/) and [roadmap](https://thepaneb.github.io/isis-report-lib/ROADMAP/).

# Installation

Base package (HTML, CSV and text; no browser):

```bash
pip install isis-report-lib
```

PDF needs the `[pdf]` extra and a Chromium download:

```bash
pip install "isis-report-lib[pdf]"
playwright install chromium
```

Other optional extras:

```bash
pip install "isis-report-lib[xlsx]"     # Excel export (openpyxl)
pip install "isis-report-lib[pandas]"   # DataFrame input
pip install "isis-report-lib[polars]"   # Polars DataFrame input
pip install "isis-report-lib[arrow]"    # PyArrow Table input
pip install "isis-report-lib[duckdb]"   # DuckDB query input
pip install "isis-report-lib[weasyprint]"  # experimental no-browser PDF (GTK/Pango)
```

> After upgrading `playwright`, reinstall the browser (`playwright install chromium`):
> each Playwright version pins a specific Chromium build.

Development install (this repo):

```bash
git clone https://github.com/thepaneb/isis-report-lib.git
cd isis-report-lib
pip install -e ".[dev]"
playwright install chromium
python -m pytest tests -q
```

Requires Python 3.11+.

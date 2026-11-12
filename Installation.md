# Installation

```bash
pip install isis-report-lib
```

Optional extras:

```bash
pip install "isis-report-lib[xlsx]"     # Excel export (openpyxl)
pip install "isis-report-lib[pandas]"   # DataFrame input
```

For PDF output, install the browser once:

```bash
playwright install chromium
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

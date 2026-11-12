# Data inputs

Build payloads from foreign shapes, then use any `generate_*`:

```python
from isis_report_lib import generate_pdf
from isis_report_lib.inputs import from_csv, from_dataframe, from_json

generate_pdf(from_dataframe(df, meta={"title": "Sales", "locale": "en-US"}))
generate_pdf(from_csv("sales.csv", delimiter=";"))
generate_pdf(from_json("payload.json"))
```

- **`from_dataframe(df, meta=None, layout=None)`** — needs `pip install isis-report-lib[pandas]`. Columns become fields; `NaN`/`NaT` → `None`, `Timestamp` → `datetime`. Friendly `ImportError` without the extra.
- **`from_csv(path_or_file, meta=None, layout=None, delimiter=",", encoding="utf-8")`** — light int/float/bool coercion (same rules as `.toon`).
- **`from_json(source, meta=None, layout=None, encoding="utf-8")`** — a list becomes `data`; a full payload dict passes through (with optional `meta`/`layout` overrides).

The CLI reads `.csv` directly: `isis-report generate data.csv -o report.pdf`.

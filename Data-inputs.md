# Data inputs

Build payloads from foreign shapes, then use any `generate_*`:

```python
from isis_report_lib import generate_pdf
from isis_report_lib.inputs import from_arrow, from_csv, from_dataframe, from_dbapi, from_duckdb, from_json, from_jsonl, from_polars

generate_pdf(from_dataframe(df, meta={"title": "Sales", "locale": "en-US"}))
generate_pdf(from_polars(pl_df, meta={"title": "Sales", "locale": "en-US"}))
generate_pdf(from_arrow(table, meta={"title": "Sales", "locale": "en-US"}))
generate_pdf(from_duckdb(conn, "SELECT * FROM sales", meta={"title": "Sales"}))
generate_pdf(from_dbapi(db_conn, "SELECT * FROM sales", meta={"title": "Sales"}))
generate_pdf(from_csv("sales.csv", delimiter=";"))
generate_pdf(from_json("payload.json"))
generate_pdf(from_jsonl("data.jsonl"))
```

- **`from_dataframe(df, meta=None, layout=None)`** - needs `pip install isis-report-lib[pandas]`. Columns become fields; `NaN`/`NaT` → `None`, `Timestamp` → `datetime`. Friendly `ImportError` without the extra.
- **`from_polars(df, meta=None, layout=None)`** - needs `pip install isis-report-lib[polars]`. Columns become fields; NaN/null → `None`; Polars dates/datetimes pass through. Friendly `ImportError` without the extra.
- **`from_arrow(table, meta=None, layout=None)`** - needs `pip install isis-report-lib[arrow]`. Accepts a PyArrow `Table` or `RecordBatch`; nulls/NaN → `None`; dates, datetimes and decimals pass through.
- **`from_duckdb(source, query=None, meta=None, layout=None)`** - needs `pip install isis-report-lib[duckdb]`. Pass a connection plus SQL, or an already-built relation; nulls/NaN → `None`.
- **`from_dbapi(source, query=None, parameters=None, meta=None, layout=None)`** - no extra: pass any DB-API connection plus SQL, or an already-executed cursor. Columns come from `cursor.description`; nulls/NaN → `None`; only cursors created by the library are closed.
- **`from_csv(path_or_file, meta=None, layout=None, delimiter=",", encoding="utf-8")`** — light int/float/bool coercion (same rules as `.toon`).
- **`from_json(source, meta=None, layout=None, encoding="utf-8")`** - a list becomes `data`; a full payload dict passes through (with optional `meta`/`layout` overrides).
- **`from_jsonl(source, meta=None, layout=None, encoding="utf-8")`** - newline-delimited JSON objects; blank lines are skipped. A path, `Path` or open file works. Same validation as the other builders.

The CLI reads `.jsonl` directly (or accepts `--input-format jsonl` for another
extension): `isis-report generate data.jsonl -o report.pdf`.

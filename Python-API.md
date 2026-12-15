# Python API

```python
from isis_report_lib import (
    # PDF / HTML / text (browser only for PDF)
    generate_pdf, agenerate_pdf, generate_pdf_from_toon, agenerate_pdf_from_toon,
    audit_pdf_fonts, decrypt_pdf,
    render_html, arender_html, render_html_from_toon,
    render_text, arender_text, render_text_from_toon, arender_text_from_toon,
    # XLSX / CSV (no browser)
    generate_xlsx, agenerate_xlsx, generate_xlsx_from_toon,
    generate_csv, agenerate_csv, generate_csv_from_toon,
    collect_tables,
    # Batch
    generate_many, agenerate_many,
    # Models, parsing, formatting
    MetaInfo, ReportPayload, ToonParser, parse_toon,
    format_value, formatter_for, field_text, sparkline_text,
    convert_layout, convert_data, build_report, infer_layout,
    is_template_format, template_header_layout,
    # Inputs + schema
    from_arrow, from_dataframe, from_csv, from_dbapi, from_duckdb, from_json, from_jsonl, from_polars, payload_schema,
    # Signing
    generate_hmac_key, generate_ed25519_keypair, sign_pdf, verify_pdf,
    SignatureInfo, HMAC_MIN_KEY_BYTES,
    # Limits + pipeline extension point
    DEFAULT_LIMITS, BaseReportService, TabularReportService,
    # Typed errors (all subclass ValueError)
    ReportError, PayloadError, LayoutError, QuotaExceededError, FormattingError,
    ExportError, PdfError, PdfOptionError, TemplateError, InputError, SignatureError,
    # Typed PDF options
    PdfOptions,
)
```

`generate_pdf(payload, pdf_options=None, template_dir=None, template_name=None,
allowed_hosts=None, limits=None, debug_dir=None)`:

- `allowed_hosts=[...]` allow-lists outbound http(s); the default denies all
  network. It must come from code, never from the payload.
- `limits={...}` is the operator quota cap (`DEFAULT_LIMITS`: 1M records /
  64 MiB); payload `meta.limits` may only tighten it.
- `debug_dir="out/debug"` writes the rendered HTML, a PNG screenshot and a
  Playwright trace (PDF only, opt-in).

Batch: `generate_many(payloads, max_concurrency=4)` keeps a shared pool and
returns results in input order; `agenerate_many` is the async variant.

Signing: `generate_hmac_key()` / `generate_ed25519_keypair()` create keys;
`sign_pdf(pdf_bytes, key, key_id=...)` appends the seal; `verify_pdf(...)`
returns a `SignatureInfo` and never raises for a malformed envelope. Keys are
at least 32 bytes (`HMAC_MIN_KEY_BYTES`).

Conventions: pipeline and render features expose an `async a...` version plus a
sync wrapper; CPU-only helpers (formatting, signing) are sync. Sync PDF calls
open/close the browser per call, async calls reuse the pool. Subclass
`TabularReportService` (or `BaseReportService`) to customize the
Fetch -> Process -> HTML -> PDF pipeline.

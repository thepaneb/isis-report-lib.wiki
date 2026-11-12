# Python API

```python
from isis_report_lib import (
    # PDF / HTML (browser only for PDF)
    generate_pdf, agenerate_pdf, generate_pdf_from_toon, agenerate_pdf_from_toon,
    render_html, arender_html, render_html_from_toon,
    # XLSX / CSV (no browser)
    generate_xlsx, agenerate_xlsx, generate_xlsx_from_toon,
    generate_csv, agenerate_csv, generate_csv_from_toon,
    collect_tables,
    # Models, parsing, formatting
    MetaInfo, ReportPayload, ToonParser, parse_toon,
    format_value, formatter_for,
    convert_layout, convert_data, build_report, infer_layout, is_template_format,
    # Inputs + schema
    from_dataframe, from_csv, from_json, payload_schema,
    # Pipeline extension point
    BaseReportService, TabularReportService,
)
```

Conventions: every public feature has `async a...` + sync wrapper; sync PDF calls open/close the browser per call, async calls reuse the pool. Subclass `TabularReportService` (or `BaseReportService`) to customize the Fetch → Process → HTML → PDF pipeline.

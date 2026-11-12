# CLI reference

```
isis-report generate INPUT [-o OUTPUT] [--input-format auto|json|toon|csv]
    [--format auto|pdf|xlsx|csv|html] [--page-format A4]
    [--template-dir DIR] [--template-name FILE]
    [--header-template FILE] [--footer-template FILE]
    [--locale en-US] [--bom] [--delimiter ,]

isis-report render INPUT [-o OUTPUT.html] [same input/template/locale options]
isis-report schema [-o schema.json]
```

- `generate`: renders to PDF/XLSX/CSV/HTML. Format comes from `--format`, else the `-o` extension, else PDF. Exit codes: `0` ok, `2` usage/input error, `1` generation failure.
- `render`: intermediate HTML to stdout (or `-o`). No browser needed.
- `schema`: prints the payload JSON Schema (editors, validation).

Examples:

```bash
isis-report generate order.toon -o report.pdf
isis-report generate data.csv --delimiter ";" --locale pt-BR -o report.xlsx
isis-report generate order.toon --format csv --bom -o report.csv
isis-report render order.toon | head -20
```

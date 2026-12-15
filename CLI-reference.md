# CLI reference

```
isis-report [--version] {generate,render,schema,keygen,sign,verify,inspect} ...

isis-report generate INPUT [-o OUTPUT]
    [--input-format auto|json|jsonl|toon|csv]
    [--format auto|pdf|xlsx|csv|html|text] [--page-format A4]
    [--locale LOCALE] [--bom] [--inline-css] [--delimiter ,]
    [--template-dir DIR] [--template-name FILE]
    [--max-rows N] [--max-bytes N] [--unlimited]
    [--allowed-hosts HOST] [--header-template FILE] [--footer-template FILE]
    [--debug-dir DIR]

isis-report render INPUT [-o OUTPUT.html]
    [--input-format auto|json|jsonl|toon|csv] [--format auto|html|text]
    [--template-dir DIR] [--template-name FILE] [--locale LOCALE]
    [--inline-css] [--delimiter ,]
    [--max-rows N] [--max-bytes N] [--unlimited]

isis-report schema [-o schema.json]

isis-report keygen [--kind hmac|ed25519] -o KEY [--public-out PUB]
isis-report sign INPUT --key-file KEY [--alg hmac-sha256|ed25519]
    [--key-id ID] [--require-key-permissions] [-o OUTPUT]
isis-report verify INPUT --key-file KEY [--alg hmac-sha256|ed25519]
    [--json] [--require-key-permissions]
isis-report inspect INPUT [--password-env VAR] [--json]
    [--extract NAME -o OUTPUT]
```

- `--version`: prints the installed version.
- `generate`: renders to PDF/XLSX/CSV/HTML/text. Format comes from `--format`, else the `-o` extension (`.txt` means text), else PDF. `.json`, `.jsonl`, `.toon` and `.csv` inputs are detected by extension; `--input-format` overrides. Exit codes: `0` ok, `2` usage/input error, `1` generation failure.
- `render`: HTML to stdout (or `-o`); with `--format text` or a `.txt` output it returns the visible-only plain-text export. No browser needed.
- `schema`: prints the payload JSON Schema (editors, validation).
- `keygen` / `sign` / `verify`: HMAC or Ed25519 signing; `verify` exits `0` only for a valid seal and accepts repeated `--key-file` for rotation. See [[Python API|Python-API]] for the library calls.
- `inspect`: prints the PDF version, page count, encryption details (cipher, V/R, key length, metadata encryption, permissions) and embedded files; `--extract NAME -o OUT` writes one attachment and `--password-env VAR` reads the password from the environment (never argv).
- Quotas: `--max-rows`/`--max-bytes` are operator caps (defaults: 1M records / 64 MiB); `--unlimited` opts out. Payload `meta.limits` may only tighten them.
- `--allowed-hosts` (repeatable) allow-lists outbound http(s) at PDF render time; the default denies all network. Never comes from the payload.
- `--debug-dir` (PDF only) writes the rendered HTML, a PNG screenshot and a Playwright trace for troubleshooting.
- `--inline-css` inlines CSS for email-friendly HTML.
- Text output uses the visible-only `render_text` export (sanitized, `REPORT DATA` boundary); no browser is needed.

Examples:

```bash
isis-report generate order.toon -o report.pdf
isis-report generate data.jsonl -o report.pdf
isis-report generate data.csv --delimiter ";" --locale pt-BR -o report.xlsx
isis-report generate order.toon --format csv --bom -o report.csv
isis-report generate payload.json --format text -o report.txt
isis-report render payload.json --format text -o report.txt
isis-report render order.toon | head -20
isis-report verify report.signed.pdf --key-file secret.key   # exit 0 = VALID
isis-report inspect report.pdf --json
isis-report inspect report.pdf --extract data.csv -o data.csv
```

# FAQ

## `ModuleNotFoundError: playwright` or missing Chromium
PDF requires the extra and the browser: `pip install "isis-report-lib[pdf]"` then
`playwright install chromium`. HTML, CSV and text work with the base package.
`BrowserType.launch: Executable doesn't exist` means Chromium is missing or was
removed by a Playwright upgrade; reinstall it.

## How do I debug a PDF that renders wrong?
Pass `debug_dir="out/debug"` to the API (or `--debug-dir out/debug` to the CLI):
it writes the rendered HTML, a PNG screenshot and a Playwright trace. It is
opt-in and PDF-only.

## Does it read JSONL?
Yes: `from_jsonl("data.jsonl")` or `isis-report generate data.jsonl -o report.pdf`
(also `--input-format jsonl`). One JSON object per line; blank lines are skipped.

## Tests hang / take forever in CI
Fixed in v0.4.0+ (single session loop, no cross-loop browser close, `faulthandler` dumps). On old versions: `pytest -m "not browser"`.

## Empty PDF / missing values
The template iterates `row.fields` — raw records without `layout` are wrapped automatically; records already in `{"fields": ...}` format pass through. Check `render_html()` output first (no browser needed).

## Totals show nothing
Aggregates need `"aggregate"` on the field **and** numeric values. Non-numeric values are skipped; empty sets render empty (no zero-noise). Verify with `render_html()`.

## XLSX numbers come out as text
Cells keep raw numerics with Excel number formats — unless the input value wasn't numeric (e.g. `"1.234,50"` string). Prefer raw numbers in `data`; formatting happens at render.

## Excel PT opens CSV with mojibake
Use `bom=True` / `--bom` (UTF-8 BOM) and `delimiter=";"`.

## `.toon` parse error
Check indentation (2 spaces per level) and `key[n]:` counts. Deeply nested input is rejected with `ValueError` on purpose.

## Unknown locale
`meta.locale` accepts BCP 47 (`pt-BR`, `en-US`, …). Unknown values raise `ValueError` at render time.

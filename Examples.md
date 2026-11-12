# Examples

All live in `examples/` (binaries are never committed — generate locally):

- **`generate_example.py`** — builds `sales_order.pdf` (dict payload) and `sales_order_toon.pdf` (`.toon`): 60-row items table breaking across pages, fees table with totals, group footers, grand summary, page footer with date/page/brand.
- **`sales_order.toon`** — the same report in `.toon` syntax (compact layout with aggregates).
- **`board_pack.py`** — composed document: text + table + KPI + bar/line charts, and a bank `statement` with running balance.
- **`custom.jinja`** — minimal custom template referenced by `template_dir`/`template_name`.

```bash
python examples/generate_example.py
python examples/board_pack.py
isis-report generate examples/sales_order.toon -o report.xlsx
```

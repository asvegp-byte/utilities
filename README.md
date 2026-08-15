# Contractor Code-Compliance Calculators

Three single-file HTML planning tools for commercial HVAC contracting work. No build step, no dependencies, no server — everything runs in the browser.

| File | Tool | Code basis |
|---|---|---|
| `gas.html` | Gas piping sizer, longest-length method | 2018 IFGC §402.4.1, Table 402.4(2) |
| `electrical.html` | HVAC branch circuit checker | 2017 NEC Art. 440, Table 310.16, 250.122, 210.63 |
| `airflow.html` | Airflow & building balance checker | 2018 IMC §403, TAB ±10% convention |
| `index.html` | Landing page | — |

## Design principles

1. **Every output cites its source.** Each result line carries the code section or table a reviewer should check it against, and each tool ends with a "reviewer verification block" listing exactly what a plans examiner looks for.
2. **Blue-on-yellow inputs, calculated everything else** — same convention as the estimating workbooks.
3. **Conservative rounding.** The gas sizer rounds design length UP to the next table row.
4. **Printable.** The Print button produces a clean verification sheet for the permit file.

## Deploy on GitHub Pages (free)

1. Create a repository (e.g. `code-calculators`).
2. Upload the four `.html` files and this README to the repository root.
3. Repository **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save**.
4. The site publishes at `https://<username>.github.io/code-calculators/` within a minute or two.

Updates: edit a file on GitHub (or push), and Pages republishes automatically.

## When you would need Replit (or any server) instead

Only if you want things static hosting cannot do: saving jobs between sessions across devices, sharing a filled-in calculation by link, user accounts, or a shared company job database. A good middle step that stays on Pages: `localStorage` persistence and URL-encoded state (a filled calculator that can be emailed as a link). Ask for either — both are straightforward additions.

## Verify before trusting

The capacity and ampacity tables are transcribed. Before any output goes on a permit drawing, check the cited cell against the printed code. Jurisdictions amend codes — e.g., City of Show Low publishes its own gas test spec (3 psi / 10 min on a 1/10-lb gauge).

## Disclaimer

Planning aids, not engineering. Final sizing and compliance are the responsibility of the licensed contractor and the authority having jurisdiction.

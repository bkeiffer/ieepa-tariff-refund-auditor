# IEEPA & CAPE Tariff Refund CSV Auditor

**Live site:** [maplineops-tariff-auditor.pages.dev](https://maplineops-tariff-auditor.pages.dev) (Cloudflare Pages)

A free, browser-local **IEEPA & CAPE tariff refund CSV auditor** for U.S. importers of record, finance teams, and customs brokers reviewing ACE ES-003 (Entry Summary Line Tariff Details) exports. Drop in an ES-003 CSV, and the auditor separates IEEPA duty lines (HTS 9903.01 and 9903.02) from Section 122 (9903.03) and Section 301 (9903.88) lines, places every entry on the liquidation timeline against the 80-day CAPE and 180-day protest windows, and flags entry-number format, importer-number, entry-type, protest, control-status, and Chapter 99 value issues. It also includes a searchable decoder for CAPE file and entry validation messages, a refund payout and Form 4811 checklist, a pre-CAPE vs. post-CAPE snapshot diff, and CAPE declaration batch files.

No sign-up and no backend. ES-003 files, importer numbers, entry data, and results are processed only in your browser and never uploaded.

> **Informational utility only — not legal advice and not licensed customs broker advice.** Not affiliated with, endorsed by, or sponsored by U.S. Customs and Border Protection or the U.S. Court of International Trade. CBP charges $0 to file CAPE declarations. CAPE declarations are final once accepted. Verify every entry against ACE and current CBP guidance.

![IEEPA & CAPE Tariff Refund CSV Auditor](docs/desktop.png)

## Features

- **ES-003 CSV import:** comma, semicolon, tab, and pipe delimiters are detected, a UTF-8 BOM and title rows above the headings are skipped, and columns are matched by name (Entry Summary Number, HTS Number - Full, Line Tariff Duty Amount, liquidation date and status, importer number, entry type, and more). A **Review column mapping** button lets you map non-standard headings yourself.
- **Sample files:** fictional pre-CAPE and post-CAPE ES-003 exports with 18 entries, also downloadable from [`sample/`](sample/).
- **Chapter 99 split:** IEEPA duty (9903.01 / 9903.02), Section 122 (9903.03), Section 301 (9903.88), other Chapter 99, and commodity-line duty are totaled separately. Entries whose description mentions IEEPA without an IEEPA HTS line are flagged.
- **Liquidation-window triage:** Unliquidated / CAPE eligible, liquidated within the CAPE window, past the CAPE window but within the protest window, past the protest window, liquidation date unclear, or no IEEPA HTS. The as-of date and the 80 / 180-day cutoffs are editable.
- **Pre-flight flags:** CAPE or protest window closing, entry numbers that are not 11 characters, importer numbers that differ or carry a different suffix, entry types CAPE does not allow, open protests, Trade control status, suspended liquidation, goods value on a Chapter 99 line, IEEPA lines with $0 duty, and exact duplicate rows.
- **CAPE error-message decoder:** 29 file and entry validation messages from CBP's CAPE Declarations and Error Definitions Quick Reference Guide (June 2026), updated for CSMS #70729566 (December 21, 2026), which added *PSC PAYMENT PROCESSING NOT COMPLETE* and removed *UNABLE TO CALCULATE DUTY-'X' DUTY COMP CODE*.
- **Pre/post-CAPE diff:** highlights entries whose IEEPA HTS rows are no longer present, IEEPA duty changes, liquidation status changes, and entries present in only one file, with totals by importer number.
- **Exports:** triage CSV and print/PDF summary, unlocked after an informational-use review checkbox; CAPE declaration batch CSVs with an `Entry Number` header, deduplicated and split at 9,999 entries. CSV exports neutralize spreadsheet formula injection.
- **Accessible and responsive:** WCAG 2.1 AA checks with axe-core at 1366, 768, 390, 360, and 320 px, keyboard navigation, visible focus, skip link, and stacked entry cards on small screens.

![Entries by liquidation window on the sample file](docs/results.png)

![Pre-flight flags on the sample file](docs/flags.png)

## Sample result

Fictional sample, as of December 25, 2026: 18 entries, $54,795.00 IEEPA duty. Unliquidated 7 ($21,670.00), within CAPE window 6 ($15,080.00), protest window 3 ($15,705.00), past protest window 1 ($2,340.00), no IEEPA HTS 1. 13 entries carry flags. The pre/post-CAPE diff finds 5 changed entries: 4 whose IEEPA rows are no longer present and 1 liquidation status change from Suspended to Extended.

![Pre-CAPE vs. post-CAPE diff on the sample files](docs/diff.png)

## Mobile

<img src="docs/mobile.png" alt="IEEPA & CAPE Tariff Refund CSV Auditor on a mobile phone" width="320">

## Pro Pack

The optional [IEEPA & CAPE Tariff Refund Pro Pack](https://whop.com/checkout/ch_edWOPcvkiTjCQx3/) is a $49 one-time download: refund workbook with live formulas, CAPE batch prep templates and checklist, liquidation-window tracker, broker reconciliation SOP, pre/post-CAPE diff ledger sample, and refund payout & Form 4811 checklist. Informational templates only; not legal or customs broker advice.

## Run locally

~~~bash
python3 -m http.server 8000
# open http://localhost:8000
~~~

## Files

~~~
.
├── index.html    # App markup, styles, and logic (single file, no build step)
├── sample/       # Fictional pre-CAPE and post-CAPE ES-003 sample CSVs
├── robots.txt
├── sitemap.xml
├── docs/         # Screenshots used in this README
├── LICENSE
└── README.md
~~~

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops

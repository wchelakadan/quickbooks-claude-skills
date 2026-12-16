# QuickBooks Skills for Claude

Free Claude skills for small-business finance teams that use **QuickBooks Online**. Built by [Deuteronix](https://deuteronix.com), AI for Finance.

| Skill | What it does |
|---|---|
| **13-Week Cash Forecast** (`qbo-13-week-cash-forecast`) | Builds a week-by-week cash forecast from your bank balances, open invoices, bills, payroll and recurring costs. Times collections by each customer's real payment history, runs Base / Slow collections / Stress scenarios, flags weeks below your minimum cash and suggests levers. |
| **Receivables & Payables Analysis** (`qbo-ar-ap-analysis`) | Aging summaries, DSO and DPO trends, a customer scorecard (On time / Watch / At risk), concentration risk, bills due in 7/14/30 days, and a collections plan and payment plan. |

Both skills are **read-only**: they read your QuickBooks data and never create, change or send anything in QuickBooks. Each one checks its totals against QuickBooks before showing results.

## What you need

- A Claude plan that supports skills.
- QuickBooks Online connected to Claude (the QuickBooks connector or plugin).

## Install

1. Download the `.skill` file you want from the [`dist`](dist) folder (or from the latest release).
2. Upload the file in the Skills section of Claude's settings. (On work accounts, your organization may control whether you can add skills.)
3. Make sure QuickBooks is connected, then ask, for example:
   - "Build my 13-week cash forecast."
   - "Can I cover payroll for the next three months?"
   - "Who owes me money, and who should I chase first?"
   - "What bills are due in the next two weeks?"

You can also read or adapt the instructions directly in [`skills/`](skills).

## Disclaimer

These skills produce estimates from your own data. They are general financial information, not financial, tax or legal advice. Review results before acting on them.

## License

MIT. See [LICENSE](LICENSE).

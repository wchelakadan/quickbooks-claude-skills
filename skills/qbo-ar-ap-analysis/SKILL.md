---
name: qbo-ar-ap-analysis
description: Analyze QuickBooks Online receivables and payables - aging, DSO/DPO, slow-paying customers, upcoming bills and a collections and payment plan. Use for AR/AP aging, who owes me, or what to pay.
---

# Receivables and Payables Analysis from QuickBooks

Give the user a clear picture of who owes them, whom they owe, how fast money moves, and a practical plan for collections and payments, using their QuickBooks Online data.

This skill is **read-only**. Do not send invoices or reminders, record payments, or change bills while running it. If the user wants reminder emails, draft them in the conversation and send only after they approve, as a separate step.

## Before you start

1. Confirm the QuickBooks connection and which company to use.
2. Ask which part they want if it isn't clear: receivables, payables or both (default: both).

## Gather the data (read-only)

- A/R aging detail: open invoices by customer with invoice date, due date, amount due.
- Paid invoices for the last 12 months (invoice, due and payment dates).
- A/P aging detail: open bills by vendor with due date, terms, amount.
- Paid bills for the last 12 months (bill, due and payment dates).
- Revenue and cost of sales / expenses for the last 3 and 12 months (P&L).
- Current bank balances.

## Receivables analysis

1. **Aging summary**: Current, 1-30, 31-60, 61-90, 90+ days past due, as amounts and % of total.
2. **DSO**: (A/R balance / revenue for the period) x days in the period, for the last 90 days and trailing 12 months. Show the trend.
3. **Customer scorecard**: for each customer, open balance, % past due, average days paid late (from history) and a rating: On time, Watch, At risk (60+ days late or worsening).
4. **Concentration**: share of A/R held by the top 5 customers; flag any single customer above 25%.
5. **Collections plan**: ordered by amount x days late. For each: suggested action (friendly reminder, firm follow-up, phone call, payment plan) and a draft message on request.

## Payables analysis

1. **Aging summary**: same buckets as receivables.
2. **DPO**: (A/P balance / cost of sales or total expenses for the period) x days. Show the trend.
3. **Upcoming payments**: bills due in the next 7, 14 and 30 days, by vendor.
4. **Late payments**: bills past due and vendors the business has paid late before (from history), since late fees and supplier relationships are at stake.
5. **Payment plan**: a schedule that pays on time within terms, keeps a minimum cash balance (ask, or default to 2 weeks of average outflows), and notes early-payment discounts if terms show them.

## Working capital view (when both are run)

- Net position: A/R minus A/P, and cash plus A/R due in 30 days minus A/P due in 30 days.
- Cash conversion timing: DSO minus DPO, with a one-line explanation of what it means for the business.

## Output

1. **Headline**: 3 bullets: total owed to the business and how much is past due, total owed by the business and what's due soon, and the single most important action.
2. **Tables**: aging summaries, customer scorecard, upcoming payments.
3. **Plans**: collections plan and payment plan.
4. **Assumptions and data gaps.**

Offer the tables as a spreadsheet.

## Checks before you deliver

- Aging bucket totals equal the A/R and A/P balances from QuickBooks.
- Every customer and vendor with an open balance appears once.
- DSO and DPO use the same period lengths you state.

## Notes

- Be factual about customers and vendors; don't speculate about their finances.
- This is general financial information, not financial or legal advice.

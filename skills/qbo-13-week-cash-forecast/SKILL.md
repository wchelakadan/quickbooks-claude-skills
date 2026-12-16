---
name: qbo-13-week-cash-forecast
description: Build a 13-week cash forecast from live QuickBooks Online data (bank balances, open invoices, bills, payroll, recurring costs). Use for cash forecasting, cash runway or 'can I cover payroll' questions.
---

# 13-Week Cash Forecast from QuickBooks

Build a direct-method, week-by-week cash forecast for the next 13 weeks using the user's QuickBooks Online data, flag weeks that fall below a minimum cash level, and explain every assumption.

This skill is **read-only**. Never create, edit, categorize, send or delete anything in QuickBooks while running it. If the user asks for changes (for example, sending reminders), finish the forecast first and treat the change as a separate, approved step.

## Before you start

1. Confirm the QuickBooks connector or plugin is connected and which company to use. If several companies are connected, ask which one.
2. Ask only for what you cannot get from QuickBooks, in one short question:
   - Minimum cash level to flag (default: 2 weeks of average outflows).
   - Known one-off items in the next 13 weeks (loan payments, tax payments, owner draws, large purchases, expected deposits).
   - Week start day (default: Monday).
   If the user doesn't answer, use the defaults and list them as assumptions.

## Gather the data (read-only)

Pull, for the selected company:

1. **Opening cash**: current balances of all bank accounts (exclude credit cards and loan accounts; list them separately as liabilities).
2. **Receivables**: every open invoice with customer, amount due, invoice date and due date (A/R aging detail).
3. **Customer payment history**: invoices paid in the last 6-12 months, with invoice date, due date and payment date.
4. **Payables**: every open bill with vendor, amount, due date and terms (A/P aging detail).
5. **Payroll**: recent payroll runs (amount and frequency) if payroll is available; otherwise estimate from payroll expense accounts in the P&L.
6. **Recurring outflows**: rent, subscriptions, loan payments, insurance, utilities. Find them from the last 3 months of expenses (same vendor, similar amount, regular interval).
7. **Recurring inflows not on invoices**: card processor deposits (Stripe, Square, Shopify, PayPal) and cash sales, averaged weekly over the last 8-12 weeks.

If a data item is unavailable, say so and use a clearly labeled estimate instead of skipping it.

## Forecast method

1. **Collections**: for each customer with payment history, compute average days paid after the due date (median if there are outliers). Place each open invoice in the week it is expected to be paid = due date + that customer's average delay. For customers with no history, use the company-wide average. Invoices already more than 90 days past due: put 50% in week 13 and flag the rest as at risk (do not count it).
2. **Card and cash sales**: add the weekly average to every week.
3. **Bills**: place each open bill in the week of its due date. Past-due bills go in week 1.
4. **Payroll**: place each run on its expected pay dates.
5. **Recurring outflows**: place on their expected dates.
6. **One-off items** from the user.
7. **Running balance**: opening cash + inflows - outflows, week by week.

Run three scenarios:
- **Base**: as above.
- **Slow collections**: every customer pays 15 days later than their average.
- **Stress**: slow collections plus card/cash sales down 20%.

## Output

1. **Headline** (2-3 sentences): lowest projected cash balance, in which week, and whether it falls below the minimum in each scenario.
2. **Weekly table** (13 columns plus total): Opening cash, Customer collections, Card/cash sales, Other inflows, Bills, Payroll, Recurring costs, One-offs, Net cash flow, Closing cash, Below minimum? Highlight weeks below the minimum.
3. **Watch list**: the 5 largest receivables at risk and the 5 largest upcoming payments.
4. **Levers**: concrete options if cash is tight, with the cash impact of each (collect specific overdue invoices, move specific bills within terms, delay a one-off purchase). Do not recommend borrowing or specific financial products; you can note that financing is an option to discuss with their accountant or bank.
5. **Assumptions**: every assumption and estimate used, and data that was missing.

Deliver the weekly table as a spreadsheet with formulas for running balances, so the user can change inputs. Keep the written summary in the reply.

## Checks before you deliver

- Opening cash equals the sum of the bank balances you pulled.
- Total forecast collections are not more than total open receivables plus forecast card/cash sales.
- Every open bill due in the 13 weeks appears exactly once.
- Closing cash of each week equals the opening cash of the next.

## Notes

- A forecast is an estimate, not a guarantee. Say so once, briefly.
- Never state figures you did not get from QuickBooks or the user; label estimates.
- This is general financial information, not financial or tax advice.

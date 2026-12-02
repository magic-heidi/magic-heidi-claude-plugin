---
name: business-expenses
description: Record, correct and review business expenses and receipts (Spesen, Belege, dépenses, frais) for a Swiss freelancer or sole proprietor in Magic Heidi, with the right Swiss VAT rate, plus simple income and expense overviews for the year. Use when the user mentions a receipt, a purchase for the business, an expense to log, or wants to know what they spent or earned.
---

# Business expenses in Magic Heidi

Answer in the user's language and use Swiss formats (CHF 1'250.00, 03.12.2026).

## Recording an expense

Use `create_expense` with:
- `amount`: the total in CHF **including** VAT, as on the receipt. Use a negative amount for a refund.
- `description`: what was bought, e.g. "Swisscom mobile subscription November".
- `date`: the receipt date (defaults to today).
- `category`: reuse a name the user already has (`list_expenses` shows the categories in use), e.g. "Office", "Software", "Travel", "Phone & internet". A new name creates a new category, so avoid near-duplicates like "Software" and "Softwares".
- `vat_rate`: the VAT in the amount. 8.1 for most purchases, 2.6 for food, books and newspapers, 3.8 for hotel stays, 0 when the receipt shows no Swiss VAT or you don't know (e.g. foreign software subscriptions).
- `payment_method` and `is_paid`: set `is_paid: true` when the user already paid it.

If the user gives several receipts at once, record them one by one and then list what you saved.

## Correcting an expense

`update_expense` changes only the fields you pass. The connector never deletes expenses. If the user wants one removed, tell them to do it in the Magic Heidi app.

## Overviews

- `list_expenses` with `year`, and `list_invoices` with `year` and `type: "invoice"`, give the numbers for a simple yearly overview: income (paid invoices), open invoices, and expenses per category.
- Present totals in CHF, rounded to the franc. Say clearly that it's an overview from Magic Heidi, not a tax return.

## Swiss context the user may ask about

- **Simplified bookkeeping:** a sole proprietorship with less than CHF 500,000 turnover a year only has to record income, expenses and its assets (Art. 957 para. 2 OR). That's exactly what Magic Heidi keeps.
- **Keep receipts for 10 years** (Art. 958f OR). A clear digital copy is enough.
- **Input VAT** (Vorsteuer, impôt préalable) on expenses can only be claimed by VAT-registered users who use the effective method. With the net tax rate method (Saldosteuersatz) there's no input tax deduction. For anything beyond this, refer the user to their fiduciary (Treuhänder, fiduciaire) or the Federal Tax Administration (ESTV / AFC).
- What counts as deductible depends on the canton and on the case. Don't promise that a cost is deductible.

---
name: unpaid-invoices
description: Find unpaid or overdue invoices, record full or partial payments, mark invoices paid and write payment reminders (Mahnung, rappel) the Swiss way, in the user's Magic Heidi account. Use when a Swiss freelancer asks who still owes them money, says a client paid, or wants to follow up on a late payment.
---

# Unpaid invoices, payments and reminders

Answer in the user's language and use Swiss formats (CHF 1'250.00, 03.12.2026).

## Who still owes money

- `list_invoices` with `status: "unpaid"` and `type: "invoice"` (quotes aren't owed). Add `year` if the user names one.
- Sort what you show by due date and split it into **overdue** (due date before today) and **not yet due**. For each, give the number, client, amount still due and how many days overdue it is.
- Total the open amount per currency. Don't add CHF and EUR together.

## Recording money that came in

- **Paid in full:** `mark_invoice_paid`.
- **Part of the amount, or the user names an amount:** `record_invoice_payment` with `amount`, `payment_method` (e.g. "Bank transfer", "Twint", "Cash"; ask if you don't know) and the `date` the money arrived. The invoice is marked paid automatically once its payments cover the total.
- Only record a payment when the user says the money arrived. Calling `record_invoice_payment` twice records it twice, so if you're unsure whether it went through, check with `get_invoice` first.
- Neither tool moves money or contacts the client.

## Writing a reminder

The connector doesn't send reminders. Draft the text, and the user can send it from the Magic Heidi app or their own email. Swiss practice:

1. **First reminder** (Zahlungserinnerung / rappel), about 10 days after the due date. Friendly: "may have slipped through", invoice number, amount, original due date, a new date about 10 days out, and the QR-bill or IBAN again.
2. **Second reminder** (2. Mahnung / 2e rappel), firmer, with a new deadline.
3. **Third reminder**, the last one, saying that the next step is debt collection (Betreibung / poursuite) through the debt collection office (Betreibungsamt / office des poursuites) at the client's address.

Legal points to keep right (Swiss Code of Obligations):
- A client is in default after a reminder, or automatically once a fixed due date agreed in advance has passed (Art. 102 OR).
- Default interest is 5% a year unless the contract says otherwise (Art. 104 OR).
- A reminder **fee** can only be charged if it was agreed in advance, e.g. in the terms and conditions or the contract. Don't add one otherwise.

Keep reminders short and polite. Most late payers simply forgot.

## Example

User: "Who hasn't paid me yet?"
1. `list_invoices` with status unpaid and type invoice
2. "3 invoices are open, CHF 4'380.00 in total. Overdue: 2026-031 Müller AG, CHF 1'600.00, 18 days overdue. Not yet due: …"
3. Offer: "Should I draft a friendly reminder for Müller AG?"

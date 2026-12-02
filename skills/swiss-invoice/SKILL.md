---
name: swiss-invoice
description: Create, check, change and send Swiss invoices and quotes (Rechnung, Offerte, facture, devis) with a Swiss QR-bill in the user's Magic Heidi account. Use when a Swiss freelancer or sole proprietor asks to bill a client, write an invoice or quote, add hours or items to an invoice, get an invoice PDF, or email an invoice to a client.
---

# Swiss invoices and quotes with Magic Heidi

Magic Heidi is invoicing software for Swiss freelancers and sole proprietors (Einzelfirmen). Its connector tools work in the user's own account. Answer in the user's language (German, French, Italian or English) and use Swiss formats: amounts like CHF 1'250.00 and dates like 03.12.2026 when you write to the user.

## Before creating an invoice

1. Call `get_invoicing_settings` once per conversation. It tells you the company name and address printed on invoices, whether the user is VAT-registered and the default payment terms. If the user is **not** VAT-registered, every line gets `vat_rate: 0`. Never add VAT for a user who isn't registered.
2. Find the client with `list_clients`. Match by name loosely, since "Müller" can be "Müller AG". If several clients match, ask which one. If none matches, offer to create one with `create_client`. A Swiss QR-bill needs the client's full postal address (street, house number, postal code, city), so ask for any missing part.
3. If the user names a product or service they bill often ("my usual consulting rate"), check `list_invoice_items` for its saved price and VAT rate before asking.

## Creating the invoice

- Use `create_invoice` with one line per service or product: `name`, `units` (hours, days or pieces) and `price` per unit. Put details on the line after a newline, e.g. "Website redesign\nNovember 2026, 3 pages".
- VAT rates per line: 8.1 standard, 2.6 reduced (food, books, newspapers, medicines), 3.8 accommodation, 0 when exempt or when the user is not VAT-registered. Most freelance services are 8.1.
- For a quote, set `type: "quote"`. A quote can't receive payments.
- The date defaults to today. Only use a date outside the current year if the user confirms it, and then set `confirm_date: true`.
- Use a currency other than CHF only if the user asks. Non-CHF invoices need a matching bank account in Magic Heidi.
- After creating it, show the user the invoice number, client, lines, total and due date. `create_invoice` only saves a draft.

## PDF and sending

- `generate_invoice_pdf` renders the PDF with the Swiss QR-bill and returns a link. It sends nothing.
- `send_invoice` emails the invoice to the client and marks it as sent. **Only call it when the user clearly asks to send that specific invoice.** Before sending, say who it goes to (the client's saved email unless the user gives another) and the amount. Only add cc addresses the user gave you. If sending fails, check the invoice with `get_invoice` before trying again, so the client isn't emailed twice.

## Changing an invoice

- `update_invoice` changes an unpaid invoice or quote. When you pass `items`, pass the **complete** list: lines you leave out are removed. Keep each existing line's `id` from `get_invoice` and change only what the user asked.
- A paid invoice can't be changed through the connector. The user can edit it in the Magic Heidi app.
- The connector never deletes invoices. If the user wants one removed, tell them to do it in the app.

## What a Swiss invoice must show (VAT-registered users)

Magic Heidi prints these automatically. They're useful when the user asks why something is on the invoice:
- supplier name, address and VAT number (CHE-123.456.789 MWST / TVA / IVA)
- recipient name and address
- date or period of the service
- what was supplied and how much
- the amount, the VAT rate and the VAT amount per rate

The QR-bill at the bottom lets the client pay by scanning it in any Swiss banking app. It replaced the orange and red payment slips in October 2022.

## Example

User: "Bill Alpine Design GmbH for 6 hours of consulting at 160 francs and send it."
1. `get_invoicing_settings` (VAT-registered: yes)
2. `list_clients` and find Alpine Design GmbH
3. `create_invoice` with one line, "Consulting", units 6, price 160, vat_rate 8.1
4. Tell the user: invoice 2026-042, CHF 960.00 + 8.1% VAT = CHF 1'037.76, due in 30 days. Then confirm "Send it to info@alpinedesign.ch?" unless they already asked to send it to that address.
5. `send_invoice` once confirmed.

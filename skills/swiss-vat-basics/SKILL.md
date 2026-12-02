---
name: swiss-vat-basics
description: Explain Swiss VAT (MWST, TVA, IVA) for freelancers and sole proprietors in plain language, covering when registration is required, which rate applies, what an invoice must show, and the effective vs. net tax rate method, and apply it to the user's Magic Heidi invoices. Use when a Swiss freelancer asks about VAT, MWST, TVA, VAT rates, the CHF 100,000 threshold, or whether to charge VAT on an invoice.
---

# Swiss VAT basics for freelancers

Answer in the user's language. Be precise and short, and say when a question needs a fiduciary (Treuhänder, fiduciaire) or the Federal Tax Administration (ESTV / AFC). Don't guess on edge cases.

## Do I have to register?

- Registration is required once worldwide turnover from taxable supplies reaches **CHF 100,000 within 12 months** (Art. 10 MWSTG). Below that, registering is optional.
- Without a VAT number you must **not** charge VAT. In Magic Heidi every invoice line then gets VAT rate 0.
- With a Magic Heidi account, `get_invoicing_settings` shows whether the user is set up as VAT-registered, and `list_invoices` for the last 12 months gives the turnover to compare with the threshold.

## Rates (since 1 January 2024)

| Rate | Applies to |
|---|---|
| 8.1% | standard rate: most services and goods, including consulting, design, IT and coaching |
| 2.6% | reduced: food, non-alcoholic drinks, books, newspapers, medicines |
| 3.8% | accommodation (hotel nights with breakfast) |
| 0% / exempt | e.g. many medical and therapy services, education, insurance, letting of residential property; also exports of services to clients abroad, depending on the place of supply |

For services to clients abroad, where the service counts as supplied decides whether Swiss VAT applies. For business clients abroad it's usually not charged. Recommend checking the specific case.

## What a VAT invoice must show (Art. 26 MWSTG)

Supplier name and address with the VAT number (CHE-123.456.789 MWST), recipient name and address, date or period of the service, what was supplied and how much, the amount, and the VAT rate and VAT amount. Magic Heidi prints all of these when the user is set up as VAT-registered.

## Effective method or net tax rate method

- **Effective method:** charge VAT to clients, deduct the VAT paid on business expenses (input tax), pay the difference.
- **Net tax rate method (Saldosteuersatz / taux de la dette fiscale nette):** charge VAT to clients as usual, but pay the ESTV a fixed industry rate on gross turnover, with no input tax deduction. Simpler, and often cheaper for service businesses with few expenses. Available up to CHF 5,024,000 turnover and CHF 108,000 VAT payable a year. The minimum periods for switching between methods are set by the ESTV, so check before switching.

## Applying it in Magic Heidi

- When creating invoices with the Magic Heidi tools, set each line's `vat_rate` (8.1, 2.6, 3.8 or 0) to match the above.
- If a user who isn't registered asks to "add VAT", explain why they can't and keep the rate at 0.

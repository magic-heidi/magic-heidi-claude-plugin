# Magic Heidi for Claude

Swiss invoicing and simple bookkeeping for freelancers and sole proprietors (Einzelfirmen), inside Claude.

[Magic Heidi](https://magicheidi.ch) is invoicing and bookkeeping software made in Switzerland for the self-employed. This plugin connects Claude to your Magic Heidi account and teaches Claude the Swiss rules that matter when you invoice: Swiss QR-bills, VAT (MWST / TVA / IVA) rates, payment reminders and receipts.

## What you can ask

- "Create an invoice for Müller AG for 12 hours of consulting at CHF 150 and email it to them."
- "Which invoices are still unpaid, and which are overdue?"
- "Alpine Design paid CHF 500 of invoice 2026-041 today by bank transfer."
- "Draft a friendly payment reminder for the overdue Müller invoice."
- "Add a CHF 89.90 expense for my Swisscom bill from 3 November."
- "Do I have to register for VAT? I made CHF 82,000 this year."

## What's inside

| Component | What it does |
|---|---|
| `magic-heidi` MCP server | Connects to `https://mcp.magicheidi.ch/mcp`, the Magic Heidi connector. You sign in to your Magic Heidi account with OAuth the first time. |
| `swiss-invoice` skill | Creating, changing and sending invoices and quotes with a Swiss QR-bill |
| `unpaid-invoices` skill | Open and overdue invoices, recording payments, Swiss-style reminders |
| `business-expenses` skill | Recording expenses with the right VAT rate, yearly overviews |
| `swiss-vat-basics` skill | Swiss VAT explained for freelancers: threshold, rates, invoice rules, methods |

## Data and privacy

The plugin runs no local code and installs no packages. Its only network connection is the Magic Heidi MCP server at `mcp.magicheidi.ch`, operated by Magic Heidi SA, which reads and writes your clients, invoices, quotes, payments and expenses in your own Magic Heidi account after you sign in. The connector never deletes records, never changes your account settings and never moves money. It only emails a client when you ask Claude to send a specific invoice. Magic Heidi stores data in Zurich. Privacy policy: https://magicheidi.ch/en/privacy-policy

The skills are plain instructions for Claude. They contain no code.

## Requirements

A Magic Heidi account. The free plan works; you can sign up at [magicheidi.ch](https://magicheidi.ch) or in the iOS, Android, Mac and Windows apps.

## Support

hello@magicheidi.ch · [magicheidi.ch/en/support](https://magicheidi.ch/en/support)

## License

MIT

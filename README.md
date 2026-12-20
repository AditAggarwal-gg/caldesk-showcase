# CalDesk

**An AI operations platform for calibration labs.** CalDesk reads customer emails, drafts priced quotes, and takes each job through scheduling, certificates and invoicing. People step in for approvals and anything unclear.

`Next.js 15` `React 19` `TypeScript` `Supabase` `PostgreSQL` `Claude API` `Vercel`

> **This is a showcase repository.** The source code is private because CalDesk was built with a collaborator for real business use. This page explains the product, how it works, and what I built. All examples are made up.

## The problem

Calibration labs receive most of their work by email. Requests arrive as free text, spreadsheets, scanned PDFs and forwarded threads. Someone has to read each one, find every instrument on a price list, work out the right rate and reply with a quote. After that come the visit, the readings, the certificate and the invoice.

## How it works

```mermaid
flowchart LR
    A[Customer email] --> B[Read email<br/>and attachments]
    B --> C[Match items to<br/>the price list]
    C --> D{Anything<br/>unclear?}
    D -- Yes --> E[Person checks]
    D -- No --> F[Quote ready]
    E --> F
    F --> G[Approve<br/>and send]
    G --> H[Order]
    H --> I[Schedule]
    I --> J[Certificate]
    J --> K[Invoice]
```

A lab can require approval on every quote, or let quotes that pass all the checks go out automatically.

## What I built

CalDesk is a two-person project. These are the main parts I worked on:

### Company email over IMAP and SMTP
- Connects mailboxes on a company's own domain, alongside Gmail and Outlook.
- Encrypts stored mailbox credentials with AES-256-GCM.
- Scans the inbox in batches and retries emails left unfinished by a timeout or an AI error.

### Attachment reading
- Reads Excel (`.xlsx`, `.xls`), OpenDocument (`.ods`), Word (`.docx`, `.doc`), PDF, photos and forwarded emails.
- Detects file types from the file name, declared type and first bytes, since email attachments are often mislabelled.
- Holds a quote for a person when an attachment can't be read.

### Price matching
- Combines Claude's reading of the request with rule-based checks in code.
- Picks the right line by measuring range, including thread sizes: `M27x1` is treated as 27 mm.
- Handles quantity slabs, per-area and per-point rates, and customer-agreed prices and discounts.
- Offers each available size as an option when the customer doesn't give one, then reads their choice from the purchase order.

### Quote checks
- Holds quotes with missing prices or open questions for a person to review.
- Re-checks waiting quotes when prices or details change, so outdated warnings don't keep blocking them.

### Agreed-price import
- Imports a workbook with one sheet per customer and matches its rows to the price list.
- Shows a preview before anything is saved, and keeps older rates as history.

My collaborator led other areas, including the certificate workflow, customer portal, WhatsApp integration and quote review process.

## Example

**Email received**

> Please quote for calibration of:
> 1. Thread plug gauge M27x1, 2 nos
> 2. Pressure gauge 0-10 bar, 12 nos

**What CalDesk works out**

| Item | Matched to | Why | Qty |
|---|---|---|---|
| Thread plug gauge M27x1 | Thread plug gauge, 0-50 mm | 27 mm falls within the range | 2 |
| Pressure gauge 0-10 bar | Pressure gauge, up to 25 bar | Smallest range that covers 10 bar | 12, at the 11-20 rate |

## Architecture

| Layer | Technology | Role |
|---|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript | Pages, server actions and API routes |
| Database | Supabase (PostgreSQL) | Data, sign-in and row-level security |
| AI | Claude API | Reading emails and attachments, matching items |
| Email | ImapFlow, Nodemailer, Gmail and Microsoft APIs | Reading the inbox and sending replies |
| Files | ExcelJS, SheetJS, Mammoth, word-extractor, pdf-lib | Reading attachments and creating PDFs |
| Hosting | Vercel | Deployment and scheduled daily runs |

## Engineering decisions

- **AI reads, code checks.** Claude handles messy language. Ranges, quantities and rates are checked by ordinary code, so the results are predictable and testable.
- **Unclear means a person decides.** A delayed quote is better than a wrong one, so doubts are shown to the team instead of being guessed at.
- **Businesses are kept apart twice.** Row-level security limits what each user can see, and server queries are also filtered by business.
- **Safe testing on real email.** In test mode, outgoing messages go to a test address, never to customers.

## Pilot

In a one-day pilot on a live business inbox, CalDesk read about 180 emails and sorted them into enquiries, orders, replies and mail to skip.

## Contact

**Adit Aggarwal** · [LinkedIn](https://www.linkedin.com/in/aditagg/) · [GitHub](https://github.com/AditAggarwal-gg) · contact.aditaggarwal@gmail.com

I'm happy to walk through the design or give a demo.

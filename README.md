# Bulk WhatsApp Sender — personalised messages to a contact list from your own number

> Upload Excel/CSV, write one message with {placeholders}, and send a personalised copy to everyone from your own WhatsApp. No API account needed.

**Live demo (synthetic data):** https://chitransh1410.github.io/bulk-whatsapp-sender/

![Bulk WhatsApp Sender](docs/images/app.png)

## The business problem

Teams needed to message customers in bulk: payment reminders, e-invoicing data requests, and updates. The official WhatsApp Cloud API needs a verified Meta business setup, which took time to get approved. In the meantime people were copy-pasting messages one by one.

## Who uses it

- **Collections, sales and finance teams**: anyone with a contact list and a message

## Use case: how it works day to day

1. Upload an Excel or CSV file, or paste a list. The phone column is detected automatically and numbers are normalised to international format. Invalid numbers are flagged.
2. Write the message using `{Column name}` placeholders, and preview it for the first recipient.
3. Click **Open next**: WhatsApp opens with the message typed, you press Send, and the row is marked as sent. Progress is saved in the browser.

## What I built

- Client-side Excel/CSV parsing (SheetJS), phone normalisation with a default country code, placeholder templating with fallbacks (`{Name|Sir/Madam}`)
- Send queue with Sent/Skip states, copy-results, and anti-spam guidance

## Architecture

![Architecture](docs/images/architecture.png)

## How I delivered it (FDE approach)

- Shipped as a no-dependency stopgap the same day the API route was blocked, so the business wasn't held up by platform approval
- The follow-up version uses the WhatsApp Cloud API with reply capture back into the BI report, and sends from each salesman's own registered number

## Outcome

- Bulk customer outreach without manual copy-paste, while the official API route was being approved

## Tech stack

Vanilla JS · SheetJS · wa.me deep links · localStorage

## Run it

Open `index.html` in a browser.

## About the data

Built for and used inside a mid-size manufacturer in the GCC. **Everything shown is demo data.** Companies, people, products, item codes and every figure are generated from scratch.

## Author

**Chitransh Meena** — Data Analyst working as a forward-deployed builder inside a manufacturing business: sitting with the people who run sales, the plant, procurement and finance, then shipping the tool that fixes their problem.

[GitHub](https://github.com/Chitransh1410) · [LinkedIn](https://www.linkedin.com/in/chitransh141) · [Portfolio](https://chitransh1410.github.io)

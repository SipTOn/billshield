# BillShield

Upload a bill. Code checks the maths, the odd charge gets circled, and you get one polite message to send to the company.

**[Try the live app](https://billshield-hazel.vercel.app)**

Built for the 100xEngineers Applied Gen AI hackathon (Cohort 8, Module 2, no-code track).

## The problem

People notice charges they can't explain and rarely write in, because composing the message is a chore. BillShield's job is to produce one message worth sending, not to summarise the bill.

I started by hand, with a calculator and a classmate's real bill. One line said only "Other Charges". I wrote the message, but my question made him remember what the charge was, so he never sent it. That is why the app asks "Do you know this charge?" before it drafts anything.

## How it works

1. **Upload** a PDF or photo. You can add your usual monthly amount or last month's bill.
2. **Read:** Gemini turns the bill into structured data, including where each charge sits on the page.
3. **Check:** plain TypeScript checks the total and tax, and flags vague or new charges.
4. **Ask:** you see the flagged charge circled on your bill and say whether you recognise it.
5. **Write:** Gemini drafts a short message. You edit it and send it yourself.

## Code decides the numbers

| Code | AI |
| --- | --- |
| Totals and tax | Reading the bill into lines |
| Difference from your usual bill | Finding each charge on the page |
| New charges since last month | Wording the message |
| Vague labels such as "Other charges" | |

Before a draft is shown, code checks the numbers in it against the ones it calculated. If one doesn't match, the draft is dropped and a fixed template is used instead.

A charge is marked **wrong** only when the maths proves it. Anything else is **unexplained**, and the message asks for a breakdown rather than making an accusation.

## What real bills taught me

- **Tax differs by country.** The first version assumed India's 18% GST. It now uses the rate printed on the bill, or works it out from the tax charged.
- **Tax may cover only some charges.** A Bahraini bill with VAT on some of its items looked wrong when it wasn't. The app now checks whether the tax fits any combination of charges.
- **Currencies differ.** Dinars are shown with three decimals and yen with none.

## Architecture

| Part | Built with |
| --- | --- |
| Browser app | React 19, Vite, Tailwind CSS, pdf.js |
| Server functions | Vercel: `extract-bill`, `generate-message`, `save-check` |
| AI | Google Gemini |
| Database | Supabase: five Postgres tables |

API keys stay on the server. Row-level security is on for every table, with no public access policies.

**Where to look first**

- `src/utils/mathAudit.ts`: the maths checks
- `api/generate-message.ts`: the number check on AI drafts
- `supabase/schema.sql`: the database design

## Your data

- The bill is sent to Google Gemini to be read.
- The prompt tells Gemini not to extract names, phone numbers, addresses, or account and card details.
- When you finish a check that flagged a charge, the results and your message are saved to Supabase under a random ID. **The bill file itself is not saved.**
- Your check history is also kept in your browser.

## Run it locally

You need [Bun](https://bun.sh) and a Gemini API key. Use Bun rather than npm, because `npm install` currently stops on a dependency conflict.

```bash
git clone https://github.com/SipTOn/billshield.git
cd billshield
bun install
echo 'GEMINI_API_KEY=your-key' > .env
bun run dev
```

Open http://localhost:3000. The local server covers reading bills and drafting messages. Saving to Supabase works only on Vercel.

**To deploy your own copy**

1. Run `supabase/schema.sql` in the Supabase SQL editor.
2. Import the repo into Vercel.
3. Add `GEMINI_API_KEY`, `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` as environment variables.

## Known limits

- AI can misread a blurry photo, so check the amounts against your bill.
- The number check ignores years and whole numbers from 1 to 31, because they are usually dates.
- The database stores two decimals, so three-decimal currencies such as BHD are rounded when saved. The on-screen check is not affected.
- The local server (`server.ts`) is behind the deployed functions in `api/`.
- There are no automated tests yet.

## How it was built

I planned the product, drew the line between code and AI, designed the data model and tested with real bills. AI tools wrote most of the code under my direction: Stitch for screens, Google AI Studio for the first build, then Antigravity.

**Neil Mathews** · [LinkedIn](https://www.linkedin.com/in/neil-m-suni-538094134)

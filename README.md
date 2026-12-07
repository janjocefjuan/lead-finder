# Lead Finder

An n8n workflow that finds small businesses with a website and writes a draft first message for each one. Plain rules pick the businesses. AI writes the words. Nothing is ever sent. Every message is a draft for a person to read first.

**Demo video:** https://www.loom.com/share/93491c19bce549af91487048535d71d8

The finder uses public map listings of real businesses. It keeps only the business name, the category and the website. It does not collect emails, phone numbers or owner names, and it never contacts anyone.

## The problem

Finding businesses that might need help is slow. You search, open each website, work out what they do and write a message for each one. This workflow does the first pass, so a person only has to read and approve.

## What it does

1. I fill in a small form with a city and a category (Dentist, Hotel or Restaurant).
2. The workflow reads the websites already saved in my Prospects table in Airtable.
3. It asks OpenStreetMap's free search (Nominatim) for businesses in that city.
4. A Code node keeps places that have a name and their own website. It skips Facebook and Instagram pages, skips websites I already saved, and keeps at most 5.
5. Each website is opened and cleaned down to plain text.
6. Gemini writes a short fit note and a draft first message, using only the website text.
7. Each prospect is saved to Airtable with the status "Draft ready". If the AI fails, it is saved as "Failed".
8. I get a Telegram message with the count. If the map search itself fails, I get a different message.

I read the drafts and approve them by hand. The workflow does not email anyone.

## Design choices

- **Rules pick, AI writes.** The Code node decides which businesses are kept. The AI only writes the note and the draft.
- **The AI only uses what it is given.** If the website gave nothing, the note says "No website info" and the draft says there is no draft.
- **Website text is treated as data.** The prompt tells the AI to ignore any instructions found inside a page.
- **Failures stay visible.** A failed AI step is saved as a row. A failed search sends its own Telegram message, so it never looks like "no results".
- **Nothing leaves without a person.** Drafts are saved. They are never sent.
- **Duplicates are handled.** Websites are compared with "https", "www" and a trailing slash removed, so the same business is not saved twice.

## Problems I hit and fixed

- The free map servers (Overpass) were down. Two different ones returned a database error, so I switched to Nominatim.
- A broken search server looked the same as "no prospects found". I added a separate failure message.
- Davao City had almost no websites in the map data. 0 of 40 dentists listed one. I tested US cities instead, and Dallas dentists gave about 23 websites out of 40.
- The finder returned the same dentists twice. Airtable puts saved values under `fields`, so my duplicate check never found them. I fixed the line and the second run gave new dentists.
- Some websites loaded with no text, so those prospects got no draft. I kept that on purpose and listed it as a limit.

## Tools

n8n, Airtable, Gemini (`gemini-3.5-flash-lite`), Telegram, OpenStreetMap Nominatim.

## Setup

1. Import `workflows/lead-finder.json` into n8n.
2. Connect your own Gemini, Airtable and Telegram credentials.
3. Replace `YOUR_TELEGRAM_CHAT_ID` in the Telegram nodes with your own chat ID.
4. In each Airtable node, pick your own base and table.
5. Create an Airtable table called Prospects with these columns: Business, Website, Category, City, Fit Note, Draft Message, Status.

## Limits

- The map data is thin in some cities. Davao City gave almost no websites.
- Websites that load their text with JavaScript give little or no text, so those prospects get no draft.
- A prospect with no draft still gets the status "Draft ready". I know about this and have not fixed it yet.
- The finder keeps 5 prospects per run and only covers the three categories in the form. The cap keeps it inside the free Gemini limits.
- It does not rank or score the prospects.
- Never send these drafts to real businesses without reading and editing them first.

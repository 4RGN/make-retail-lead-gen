# make-retail-lead-gen
Retail lead generation (Make, Apify, Claude)

Turns a Google Sheet row (search term, city, maximum results) into a lead list for human review.

Flow

Google Sheets → Apify Google Maps Scraper → duplicate check (Make data store) → route (website or phone-first) → Anymail Finder → website text → Claude (marketing gap and icebreaker as JSON) → Google Sheets

Results, 15 December 2026 (four consecutive runs)

• 80 businesses scraped, 67 new leads saved, 13 skipped by filters
• 1 email returned from 7 lookups (domain differs from the website, still to be checked)
• 5 minutes 28 seconds total run time, 265 operations

What broke and how I fixed it

• Missing dataset ID: mapped the actor run's default dataset ID and added a check
• Unreadable websites: fallback handlers keep the lead
• Text around the AI's JSON: extract the JSON, fall back to empty values
• Lookup timeouts: keep the lead and mark the lookup as failed

Safeguards

Nothing is sent automatically. Check data protection and cold email rules before outreach. No keys or personal data belong in this repository.

## Scenario
![Make scenario](scenario.png)

[Download the sanitised blueprint](blueprint.json). Add your own connections before running it.

## Setup
1. Import blueprint.json into Make.
2. Connect Google Sheets, Apify, Anymail Finder and Anthropic Claude.
3. Choose your spreadsheet, with "Input" and "Leads" tabs.
4. Create a data store for duplicate checks.
5. Create a data structure with text fields "gap" and "icebreaker" for the JSON step.

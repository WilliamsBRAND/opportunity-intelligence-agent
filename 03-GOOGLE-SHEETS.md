# Google Sheets — full agreed data model

Template: https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/edit

**Make your own copy on your phone:** https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy

The spreadsheet preserves the five agreed functional tabs **Global Opportunities**, **Career Opportunities**, **Startup Funding**, **Application Tracker**, **Dashboard**, plus a sixth **Setup Guide** to help a nontechnical smartphone user.

## All information each opportunity must capture

| Original requested field | Column in category sheets |
|---|---|
| Date discovered | P — Date discovered |
| Opportunity name | B — Opportunity |
| Organisation | C — Organisation |
| Country | S — Country |
| Work arrangement (remote/hybrid/onsite) | T — Work arrangement |
| Compensation (salary/grant/funding) | N — Compensation / funding |
| Eligibility (nationality, education, experience) | L — Eligibility |
| Requirements | M — Requirements |
| Deadline | F — Deadline |
| Relevance score /100 | G — Match score / 100 |
| Application method (email, website, referral) | I — Application method |
| Application link | J — Apply URL |
| Application email | K — Application email |
| Application instructions | U — Application instructions |
| Personalised email | V — Personalised email |
| Application status | H — Status |
| Follow-up date | W — Follow-up date |
| Source | O — Source URL |

Additional useful columns: **A Opportunity ID**, **D Type**, **E Location / remote** (existing legacy summary), **Q Next action**, **R Notes**. The newer S–W columns preserve the original requested structure **without shifting the existing columns** or breaking references.

The five original functional tabs are supported, and the sixth Setup Guide is intentionally additional. The Dashboard formulas count existing opportunity rows and application statuses. The **Application Tracker** records approval, actual sent/submitted status, Gmail message ID/receipt, follow-up date and response.

## Rules for research tasks

- Preserve all manual changes, formatting, data validation and summary formulas.
- Only add real, checked opportunities with original official-source URLs.
- Do not infer unknown deadlines, emails, nationality restrictions, salary, visa rules or funding.
- Classify email application only when the actual listing instructs applications by email.
- Keep **New / Review / Approved / Applied / Rejected / Closed** and application method values in existing dropdowns.
- Never mark an opportunity Applied without a confirmed send or application receipt.
- Search by source URL and organisation/title to deduplicate.
- Assign stable unique IDs `GL-0001`, `JOB-0001` and `FUND-0001`.
- Retrieve the user's résumé from private connected Drive, not GitHub.
- Only create or change rows on the user's **personal copied Sheet**. The template is read-only for daily use.

## If copying via ChatGPT is not available

Open the /copy link in Chrome or another mobile browser while signed into the correct Google account, tap **Make a copy**, and supply your **new copy URL** to ChatGPT. Confirm its file ID differs from original.

When a scheduled task cannot actually write the connected Sheet, it must report **NOT UPDATED** and provide the verified opportunities as a paste-ready table. This is safer than a fabricated success message.

Read [five-task schedule](04-AUTOMATION-GUIDE.md) and [initial setup prompt](prompts/01-INITIALIZE.md) before running your first research task.

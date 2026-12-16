# Your Google Sheets database

**Template:** https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/edit

**One-tap make-a-copy:** https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy

This template contains six tabs:
1. **Dashboard** — calculated totals for discovered opportunities, high-priority matches, email routes, applications, and responses.
2. **Global Opportunities** — development, fellowships, scholarships, conferences.
3. **Career Opportunities** — jobs, consulting, advisory roles.
4. **Startup Funding** — grants, accelerators, investors and strategic partnerships.
5. **Application Tracker** — drafts, approvals, sends and follow-ups.
6. **Setup Guide** — scoring and application rules.

## Copying by AI
Use [the initialization prompt](prompts/01-INITIALIZE.md). The agent must create a **new native Google Sheet in your Drive**, preserve six tabs, formulas, formats, dropdowns, and check its new file ID is not the template ID. Once verified, record **your copy URL** in your ChatGPT conversation. All subsequent updates go there.

If copy is not supported by the connected service, do it in your phone browser using the copy link. The original template must be accessible to you; viewer access with copy permission is sufficient.

## Required data quality
- Opportunity IDs are stable and unique: GL-0001, JOB-0001, FUND-0001.
- Each record must include a working original-source URL, organisation, title, application route, status and discovery date.
- Put **Unknown**, not a guess, when a deadline, salary, email address or eligibility criterion is unverified.
- Use the date of the original listing for recency decisions; do not pretend a resurfaced old posting is new.
- Search existing rows before inserting; prevent duplicate source URLs and duplicates by organisation + title + opening period.
- Do not write fictional opportunities, placeholder contacts or fabricated application confirmations.
- Only mark **Applied/Sent** with a verified receipt, acknowledgment, or sent message ID.
- Do not delete formatting, formulas, tabs, user notes, or manual edits during a refresh.
- The dashboard initially shows zeros because the tracker starts empty.

## On a phone
Use the Google Sheets app for scrolling and reviewing. For more complex editing options, switch your mobile browser to desktop site if needed. The AI should only work through actions actually available to its connected app.

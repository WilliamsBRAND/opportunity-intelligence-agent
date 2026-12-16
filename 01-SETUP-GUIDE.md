> **Use the newer, complete [mobile-only onboarding guide](00-START-HERE-MOBILE.md) first.** It contains all five scheduling prompts and exact smartphone setup actions; no Apps Script or extra service.

# Start here — set this up entirely on your phone

**For Oladotun Ajayi. Estimated first setup: one guided session. No PC, coding, terminal, GitHub app, API key, n8n, or paid automation subscription is needed to try the ChatGPT Plus approach.**

You already have a résumé and have connected Gmail, Google Drive, and Google Sheets to ChatGPT. This guide still checks those connections work for the exact actions needed. Do **not** publish your CV, phone, Gmail address, or other private details to GitHub.

## Step 1 — Open ChatGPT on your phone
1. Sign in to your own ChatGPT Plus account, not your friend's account.
2. Open this guide in your mobile browser. Keep this browser tab available for copying prompts.
3. Create a new conversation called **My Opportunity Agent**. If Work mode is offered, choose it for multi-step tasks requiring app interaction. Ordinary chats may work for interactive steps.
4. Confirm your Gmail, Google Drive, and Google Sheets connections in ChatGPT's Plugins/Apps settings. Connected does not automatically mean every write/send action is available.

## Step 2 — Copy the Google Sheet into YOUR Drive
**Copy link:** https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy

First paste the full [setup prompt](prompts/01-INITIALIZE.md) into ChatGPT. It asks the assistant to copy the template with its connected Google Drive action and **verify the new spreadsheet ID**. If this action is not available, open the copy link yourself in Chrome or your mobile browser, sign into your Google account, select **Make a copy**, and copy the URL of **your new sheet**. If access is denied, ask the template owner to enable viewing and copying. Never edit the owner's original.

## Step 3 — Find your CV
Make a private Google Drive folder called **Opportunity Agent**. Move or upload your latest résumé into that folder. If you already have it in Drive, leave it there; ask ChatGPT to locate it and confirm that it's the latest version. A different role may need a different résumé; have ChatGPT suggest tailored versions, but never invent experience or qualifications.

Optional: add a LinkedIn profile document, a short biography, and an OppverseAI pitch deck. Do not upload passwords or government IDs unless a verified application explicitly requires them.

## Step 4 — Confirm your background
Open [profile checklist](02-PROFILE-TEMPLATE.md) and answer only missing items. The opportunity priorities are already supplied, but nationality, permitted work locations, education, years of experience, and salary minimum must be confirmed before determining eligibility.

## Step 5 — Run a small test first
Paste [daily discovery prompt](prompts/02-DAILY-RESEARCH.md). Ask for **three** verified opportunities: one development programme, one job, one funding opportunity. Confirm the original source links, deadline, eligibility, and that the new rows were added to **your copy**, not the template.

Then paste [application prompt](prompts/03-APPLICATIONS.md). Ask for **one** email draft, review it and its CV attachment. Send a test only to your own email address with your approval. Never claim an email was sent until Gmail returns a sent confirmation or message ID.

## Step 6 — Turn on a schedule only after the test
Read [scheduling guide](04-AUTOMATION-GUIDE.md) for the original **five** distinct tasks (6 AM global opportunities, 7 AM jobs, 8 AM startup funding, 10 AM applications, 6 PM monitoring). Scheduled research is useful, but a scheduled task may be unable to use an app action that worked interactively. Configure and test the trigger in *his account*, not someone else's. If scheduled Google Sheets writes or Gmail actions fail, use the manual phone workflow or an optional cloud automation later.

## Step 7 — Everyday use
Open Google Sheets on your phone to see new matches. Review draft applications in Gmail, check original source pages, and approve or reject each application. Follow up from the tracker. Keep the sheet as the record of truth.

**Ready-to-share rule:** This repository is a private instruction kit, not a deployed service. The owner must invite you to the private repository, or share the guide content separately. You do not need a GitHub account to operate the agent once the prompts have been copied into ChatGPT.

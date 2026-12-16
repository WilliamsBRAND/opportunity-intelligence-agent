# START HERE — ChatGPT Plus, on your phone only

This is the **complete setup sequence for Oladotun**. You do not need a laptop, desktop browser, code, API key, GitHub Actions, Google Apps Script, n8n, Make or Zapier. GitHub only stores these instructions. Gmail, Google Drive and Google Sheets are already connected to your own ChatGPT account, and your résumé is already in Google Drive (per your setup information).

**Important:** This project uses ChatGPT's native **Scheduled** feature and connected apps. We cannot turn on tasks inside your account from someone else's account. You will do the five short scheduling actions in ChatGPT on your own phone. A scheduled task that cannot reach an app must report the problem; it must never pretend it updated your spreadsheet or sent an application.

## Step 1 — Open your own ChatGPT mobile app

Open the ChatGPT app on Android/iPhone and sign into your own Plus account. Check **Settings → Plugins / Apps** and confirm Gmail and Google Drive are connected. Google Docs/Sheets functionality is provided through the Google Drive app integration. If you see **Work** in your ChatGPT interface, select Work for the multi-step connected-app setup; if you cannot see Work, use an ordinary conversation and ask ChatGPT to perform supported actions.

## Step 2 — Copy the template

Paste the entire text in [Prompt 01 — Initialise](prompts/01-INITIALIZE.md) into your ChatGPT conversation. It tells ChatGPT to make a native copy of this template:

**[Tap to make your Google Sheet copy](https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy)**

If ChatGPT cannot copy via your connected Drive app, tap that link in your phone browser and choose **Make a copy**. Paste the URL of **your** copy into the same chat. Your own Sheet must have a different ID from the owner's original. The template owner must allow viewers to make copies.

## Step 3 — Tell ChatGPT which résumé to use

In the same conversation, send:

> Find my latest résumé in my connected Google Drive. Show me the filename and modified date before using it. Use only information supported by this résumé when assessing my qualifications or drafting job applications. Tell me which personal eligibility details are missing, but do not guess.

Confirm the correct résumé. Fill only missing private details using [Profile template](02-PROFILE-TEMPLATE.md). Don't add personal information or your résumé to GitHub.

## Step 4 — Test the three research pipelines

Paste [Daily test research prompt](prompts/02-DAILY-RESEARCH.md), ask for one real verified development opportunity, job and startup funding opportunity, and confirm they were added to the correct tabs of **your Sheet copy**. You can open the Google Sheets app on your phone and check. If ChatGPT cannot write to the Sheet, it must explicitly say so rather than claim success.

## Step 5 — Test one email draft safely

Paste [Application prompt](prompts/03-APPLICATIONS.md). Ask ChatGPT to draft one application using your correct résumé. Review the official application instructions, recipient and required attachments. **Do not authorise any real application email yet**. Test a draft in Gmail or, with your approval, an email sent **to yourself** with the correct attachment. Check your Gmail Sent folder before treating it as sent.

## Step 6 — Ask ChatGPT to create all five daily schedules for you (WAT)

**Easiest option:** Open [the one-shot activation prompt](prompts/10-ACTIVATE-ALL-FIVE.md), copy it and paste it into your ChatGPT conversation **after finishing the test**. Ask ChatGPT to execute it. The prompt instructs ChatGPT to create all five tasks directly, using the real URLs from your personal setup, and to verify their status. You should not need to create the tasks individually if the account exposes task creation. If it can't, it must say so. You may instead follow the manual per-task steps below.

Open **Scheduled** in ChatGPT (on supported mobile apps or chatgpt.com in your mobile browser), or ask ChatGPT directly to schedule a task in your conversation. Use **one prompt per task**. The table links below open copyable prompts:

| Local time | Task | Prompt |
|---|---|---|
| **6:00 AM WAT** | Global opportunities | [Copy 6 AM prompt](prompts/05-GLOBAL-DEVELOPMENT-TASK.md) |
| **7:00 AM WAT** | Job discovery | [Copy 7 AM prompt](prompts/06-JOBS-TASK.md) |
| **8:00 AM WAT** | Startup funding | [Copy 8 AM prompt](prompts/07-STARTUP-FUNDING-TASK.md) |
| **10:00 AM WAT** | Application preparation | [Copy 10 AM prompt](prompts/08-APPLICATION-TASK.md) |
| **6:00 PM WAT** | Gmail monitoring | [Copy 6 PM prompt](prompts/09-MONITORING-TASK.md) |

For each: open the prompt link, copy the content, **replace MY_GOOGLE_SHEET_URL with your actual new copied Sheet link and MY_RESUME_DRIVE_URL with your actual private CV link**, paste the full edited prompt into ChatGPT and tell it: **"Schedule these instructions to run every day at [TIME] Africa/Lagos using my connected Google apps and my own copied Sheet URL. Confirm the task was created and show me the schedule."** Check each task appears in Scheduled, with the correct time, and enable phone notifications.

**Do not assume task creation means connected-app access works in scheduled mode.** After its first run, open your Sheet and Gmail to confirm what actually changed. If the app action needs approval, review the approval notification. If it doesn't run, use the manual option in the next section and report the limitation.

## Step 7 — Daily operating routine

Every morning inspect your copied Sheet and new high-priority matches. At 10 AM review the approval queue in ChatGPT/Gmail. Approve each **verified, personalised** application individually; do not use blanket auto-send or mass cold emails. At 6 PM review responses, interview invitations and follow-ups.

**If schedules are unavailable:** From your phone, open ChatGPT and manually paste the applicable prompt at its intended time. Connected-app actions may still work in a live chat even if unattended scheduled execution does not. This is the accurate fallback—not a claim of full automation.

## When is setup finished?

Only when (1) you have your own working Sheet copy, (2) your correct résumé is identified, (3) three real sources are logged without duplicates, (4) an approved draft/attachment is tested, (5) all five schedules are **actually listed in Scheduled**, and (6) the first actual run confirms real write/read actions or shows a clear unsupported-capability notice.

[Full automation and approvals guide](04-AUTOMATION-GUIDE.md) · [Test checklist](tests/CHECKLIST.md) · [Troubleshooting](06-TROUBLESHOOTING.md)

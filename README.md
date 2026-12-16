# Opportunity Intelligence Agent

**A practical, phone-only AI opportunity assistant for Oladotun Ajayi.** It finds and assesses verified fellowships, jobs and funding opportunities for OppverseAI; tracks them in Google Sheets; prepares Gmail applications; and helps follow up.

> **Start on your phone:** [OPEN THE COMPLETE MOBILE SETUP](00-START-HERE-MOBILE.md). It starts from the user's already connected Gmail/Drive and existing résumé, uses ChatGPT Plus Scheduled tasks, and needs no code or separate automation platform.

## Your Google Sheets database

- **[Tap here to make your own copy](https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy)**
- [View the original template](https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/edit) (do not use the original for daily updates)
- The template has six tabs: Dashboard, Global Opportunities, Career Opportunities, Startup Funding, Application Tracker and Setup Guide.

The [initialisation prompt](prompts/01-INITIALIZE.md) first asks ChatGPT to make a native Sheets copy **in your Google Drive**, if the connected action supports it. If it cannot, you can tap the copy link from your phone and select **Make a copy**. The AI must verify the copy has a new file ID before updating anything.

## Follow in this order

1. [00 — Complete phone-only setup and five scheduling steps](00-START-HERE-MOBILE.md) — start here.
2. [01 — Phone-only setup guide](01-SETUP-GUIDE.md) — follow the exact steps.
3. [02 — Profile checklist](02-PROFILE-TEMPLATE.md) — fill only missing eligibility details privately.
3. [03 — Google Sheets guide](03-GOOGLE-SHEETS.md) — preserve formatting and avoid duplicate rows.
4. [Prompt 01 — Initialize the assistant](prompts/01-INITIALIZE.md) — make your Sheet copy, find your CV and verify app access.
5. [Prompt 02 — Discover real opportunities](prompts/02-DAILY-RESEARCH.md) — research and update verified entries.
6. [Prompt 03 — Prepare applications](prompts/03-APPLICATIONS.md) — verify application route, draft and get approval.
7. [Test checklist](tests/CHECKLIST.md) — test with three real opportunities and one approved email to yourself.
8. [04 — Automation guide](04-AUTOMATION-GUIDE.md) — configure the original five scheduled tasks only after testing.
9. [Prompt 04 — Monitor and follow up](prompts/04-FOLLOW-UP.md) — track replies and draft next steps.
10. [Email application rules](05-EMAIL-APPLICATIONS.md), [email template](templates/application-email.md), [troubleshooting](06-TROUBLESHOOTING.md).

## Five daily AI agents (WAT)

| Time | Agent | Direct prompt |
|---|---|---|
| 6:00 AM | Global opportunities | [6 AM prompt](prompts/05-GLOBAL-DEVELOPMENT-TASK.md) |
| 7:00 AM | Job discovery | [7 AM prompt](prompts/06-JOBS-TASK.md) |
| 8:00 AM | Startup fundraising | [8 AM prompt](prompts/07-STARTUP-FUNDING-TASK.md) |
| 10:00 AM | Application preparation | [10 AM prompt](prompts/08-APPLICATION-TASK.md) |
| 6:00 PM | Application monitoring | [6 PM prompt](prompts/09-MONITORING-TASK.md) |

[Complete five-task setup and limitations](04-AUTOMATION-GUIDE.md). All five are *instructions*, not yet active automations. The original five functional Sheet tabs are present, plus one additional Setup Guide. The 17 required fields in the initial plan are present; additional tracking fields are included.

## What is already available

- ChatGPT Plus on the phone, per owner confirmation.
- Gmail, Google Drive and Google Sheets connected to the user's ChatGPT account, per owner confirmation.
- A current résumé is available in Drive; its exact location and version must be checked during setup.
- A formatted opportunity database template is ready.

## What this repository does NOT do automatically

GitHub hosts **instructions and copyable prompts**. It does not itself run daily searches, edit Sheets, or send emails. Scheduled ChatGPT tasks might not have access to the same connector actions as interactive sessions. Sending email and CV attachments can require approval and may be unsupported in unattended tasks. These capabilities must be tested on Oladotun's account, and the guide includes a fully mobile manual fallback.

**Safety:** Never upload private résumés, Gmail messages, passwords, tokens, identifying documents, or private pitch details to this repository. Apply only to verified, relevant opportunities. Don't claim an application was sent/submitted without evidence. Do not automatically send unapproved applications.

**The only required actions by Oladotun are inside his own ChatGPT and Google accounts; nobody else can schedule or authorize those tasks for him.**

**For the repository owner:** This repository is private. Invite Oladotun as a GitHub collaborator if he will read the guide here, or provide him with the instructions through another accessible channel.

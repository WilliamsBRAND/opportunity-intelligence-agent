# Opportunity Intelligence Agent — mobile-only ChatGPT setup

**Oladotun Ajayi can start from his phone with one self-contained prompt.** There is no code, Google Apps Script, API key, n8n, GitHub Actions, terminal, or laptop required in the ChatGPT-first workflow.

## [START HERE: Copy the one-prompt setup into ChatGPT](00-START-HERE-MOBILE.md)

The master prompt tells ChatGPT to do **all available work itself**: copy the prepared Google Sheets template into Oladotun's Drive, retrieve his existing CV, inspect the six tabs, research three initial opportunities, draft an application, and **create five scheduled tasks** with all their instructions embedded. He should only approve requested app/task actions and confirm details not in his résumé.

### Five tasks in Nigerian time

| 6 AM | 7 AM | 8 AM | 10 AM | 6 PM |
|---|---|---|---|---|
| Fellowships | Jobs | Funding | Application drafts | Gmail response tracking |

The original source spreadsheet: https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/edit

Fallback make-copy link: https://docs.google.com/spreadsheets/d/1s7iNf-UKde7sCb_ZOT0lBMsDqD6ykNTzIvVHYl_QfqQ/copy

The template has five operational tabs (Global Opportunities, Career Opportunities, Startup Funding, Application Tracker, Dashboard) and one extra Setup Guide tab.

### What happens after a job is discovered?

The 10 AM assistant checks the official listing's application route. For an **email-only** role, it pulls the user's current résumé and any writing scripts from connected Drive/Gmail; otherwise it writes a personalised email from scratch. It prepares the correct recipient, subject, body and required attachments, saves a draft and queues the exact application for approval. **After approval**, it uses connected Gmail to send, verifies the provider's successful-send result, logs the sent ID and timestamp in Application Tracker, and schedules follow-up. For website-only roles, it provides the required form/portal instructions instead of sending an unauthorised email. The 6 PM agent monitors real application replies in Gmail.

[Full Gmail application pipeline](templates/EMAIL-SENDING-WORKFLOW.md) · [Job email script](templates/job-application.md) · [Fellowship script](templates/fellowship-application.md) · [Funding outreach script](templates/startup-funding-email.md)

### Where the rest of the repo fits

The files `01-SETUP-GUIDE.md` through `06-TROUBLESHOOTING.md`, the additional prompts in `prompts/`, the email template in `templates/` and test checklist in `tests/` are **reference material for troubleshooting**. Oladotun should not have to read them to initiate the setup. The single master prompt is the primary entry point and includes the five full schedules.

### Permissions and execution truthfulness

The repository cannot give access to Oladotun's personal accounts; ChatGPT running inside *his account* requests applicable app/task approvals. Important actions such as sending external application emails should require approval. Connected app actions and scheduled execution vary by account and supported task mode; verify actual task creation and real subsequent Sheet/Gmail effects. **This repository is a setup instruction kit, not an already running service.** Never claim that schedules or emails are active on his account until verified.

The repository is private. The owner must grant collaborator access, or share the master prompt as text separately. Do not store credentials, résumés, Gmail content or private personal information in this repository.

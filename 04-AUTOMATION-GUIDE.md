# Automation — begin with three tasks, not five

**Important:** ChatGPT Plus scheduled tasks are *not* guaranteed to support every connected-app action, file retrieval, long research run, or Gmail send without approval. Confirm the current limits and permissions in **your own account**, then test each task. A task being scheduled does not prove that it updated the Sheet or sent email. This repository contains instructions, not a running background service.

## Task A — Morning discovery (suggested 7:00 AM WAT)
Run the complete [research prompt](prompts/02-DAILY-RESEARCH.md). Use only **your copied Sheet URL** and your private résumé in Drive. Discover, verify, score and record eligible programmes, jobs and startup opportunities. Email/send a digest or notification only if supported. If Sheet writing fails, provide a clearly labelled paste-ready table and report **NOT UPDATED**.

## Task B — Applications review (suggested 11:00 AM WAT)
Run [application preparation](prompts/03-APPLICATIONS.md) against the best **approved** matches. Draft emails and cover letters, link the correct résumé, and classify website applications separately. Do not send unapproved applications. If scheduled Gmail drafts/attachments are unsupported, prepare the draft text for review in the next live conversation.

## Task C — Response/follow-up review (suggested 6:00 PM WAT)
Run [response monitoring](prompts/04-FOLLOW-UP.md) against only the application Gmail account and relevant threads. Mark replies and next steps; do not send unapproved follow-ups. If inbox search or Sheets writing is blocked, report the limitation and provide a manual checklist instead of pretending the task ran.

## Turn each on from your phone
1. Paste the full task prompt into ChatGPT and ask to **schedule it every day at the stated time in Africa/Lagos**.
2. Confirm ChatGPT shows a created task with the correct time and frequency.
3. Permit notifications in the ChatGPT mobile app.
4. Trigger or inspect the first completed execution. Check the **new spreadsheet** for real new rows and the correct statuses.
5. Verify any email draft or send in Gmail, including actual attachment. If unavailable, keep a manual approval step.

## Do not assume
- Scheduling is not the same as sending mail or writing Google Sheets.
- Google Drive being connected does not guarantee that a scheduled task can access CV bytes or attach them to Gmail.
- The Google Sheet must be owned by or editable by the user's connected Google account.
- All applications need manual relevance and eligibility review before submission.

## Fallback that still works on a phone
Every morning open ChatGPT and manually run the research prompt. Check the outputs, update or paste rows into Sheets. When ready, copy an application draft into Gmail and attach the résumé using the Gmail mobile app. This is **assisted**, not autonomous, but requires no PC or additional subscription.

Do not use GitHub Actions, unattended email loops, or a cloud automation platform unless a later, separately approved technical upgrade is requested. 

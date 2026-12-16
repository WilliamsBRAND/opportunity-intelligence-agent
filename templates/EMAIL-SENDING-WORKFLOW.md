# HOW APPLICATION EMAILS ARE ACTUALLY SENT — complete operational flow

**Oladotun's Google Gmail/Drive/Sheets are connected to ChatGPT.** No Google Apps Script, terminal, API keys, no-cost additional service, browser extensions or PC. This is the complete **AI-managed workflow**. ChatGPT must use the connected Gmail send/draft action when supported, and a permission card when required.

## 1. Research and qualification happens BEFORE any send

The daily research agents search authoritative job/fellowship/funding pages and append qualifying results to Oladotun's own copied Google Sheet. A company having a generic `info@` email **does not** mean that they accept applications by email. Classify:
- **Email**: official posting explicitly instructs applicants to email a named address.
- **Website**: official posting requires online form. Don't email just because an address exists.
- **Referral**: it requires introduction/nomination.
- **Unknown**: source cannot verify method; research further.

Always capture listing URL, organisation, title, deadline, eligibility, verified recipient, exact required subject, documents and source evidence. Exclude ineligible, closed, unverified, suspicious or fee-based postings from automatic email preparation.

## 2. Use the existing CV and write a personalised message

Find and open Oladotun's real latest résumé in **his connected Google Drive**. If multiple versions, ask only which one. Read exact accomplishments, dates and qualifications; never invent metrics or eligibility.

Choose the best matching email script from [templates](application-email.md):
- Career job: [job email](job-application.md).
- Fellowship/development programme: [programme email](fellowship-application.md).
- OppverseAI funding/outreach: [startup funding email](startup-funding-email.md).

Templates are **starting points**, not messages to send unchanged. Follow official application instructions and write individually specific content, attaching the required CV/letter/deck only if available and requested. Do not attach private pitch materials without approval.

## 3. Prepare the approval queue in the spreadsheet

For each verified **email-route** match, create/update **Application Tracker**, one row per Opportunity ID:
- `Opportunity ID`: link to original category tab and posting.
- `Opportunity / Organisation / Category`: exact source details.
- `Application method`: Email.
- `Recipient email`: address verified from official instructions.
- `Application link`: official listing URL (for audit).
- `Draft email / cover letter`: complete subject and body, or an actual draft link if Gmail returns one.
- `CV / document link`: actual private Drive reference to the right attachment, not a placeholder.
- `Approval`: Pending.
- `Status`: Draft (or Ready once all required attachments and fields verified).
- `Sent date / Evidence ID`: empty until a send is confirmed.

Also copy the final body into `Personalised email` in the original opportunity category tab, with exact instructions in `Application instructions`. Preserve manual edits and avoid duplicate tracker records.

Use the connected Gmail **create draft** action if available, with the verified To/subject/body, **and attach the CV or other required file** if the action supports attachments. If the connected draft/send action cannot attach the CV, **do not send a bare email in violation of the posting**. Hold the draft and tell Oladotun the one necessary phone action: open Gmail, attach the verified CV and tap Send.

## 4. Approval and sending

The 10 AM task surfaces an approval list to Oladotun on his phone:

> Application ready: **[role] — [organisation]**  
> Recipient: [verified address]  
> Subject: [official format]  
> CV: [filename, attached yes/no]  
> Deadline: [verified deadline]  
> Action: **Review and approve / skip**.

**No blanket permission or hidden mass emailing.** A high match score is not permission to send. When Oladotun approves the exact recipient, body and attachment, ChatGPT uses the authorised **connected Gmail send action**, handles any app approval prompt, and then checks the result. An approval in the tracker is a business review signal, not evidence the email is already sent.

If the app cannot send from scheduled Work, the pending item should be presented in a live ChatGPT conversation with Gmail connected, for the user to approve and send. If connected Gmail cannot attach files in that context, prepare a Gmail draft and ask Oladotun to attach the correct CV in the mobile Gmail app. These are capability fallbacks, not a different automation platform.

## 5. Confirm what really happened

Immediately after a successful send action, capture a Gmail message identifier, exact recipient, time and approved final content (or direct Gmail sent-item link if available). Update:
- **Application Tracker** `Status = Sent`, `Sent date` with actual timestamp, `Evidence / sent ID` with provider ID; `Approval = Approved`.
- Original opportunity tab `Status = Applied` **only if** sending completes the listing's official application requirements.
- `Follow-up date` when reasonable and consistent with application instructions.

If the send action fails, keep `Status = Ready` or `Draft`; record the error in notes. **Never** mark Sent/Applied without evidence. For website applications, the agent prepares materials but does not claim submission until portal confirmation.

## 6. 6 PM monitor and follow up

Search Gmail for responses to *actually sent* applications by the official recipient/organisation, subject and original Gmail thread/message ID. Categorise: acknowledged, interview requested, more documents, declined, follow-up needed, needs review. Log only verified responses. Draft follow-ups in the tracker; ask approval before sending. Interviews with specific times should be flagged prominently; calendar events require separate explicit consent.

## 7. What the user approves

1. First-time app access/copy prompts as presented by ChatGPT (if requested).
2. Identity or CV selection only when ambiguous.
3. The actual final email recipient/body/files and any Gmail send permission.
4. Any form submission or sensitive personal information sharing.
5. Any unsupported attachment step in the Gmail mobile app.

**All discovery, matching, drafting, tracking, and preparation must be handled by ChatGPT where the connected app actions permit.** If a scheduled task cannot access an app, it must give a clear approval/action card or a specific blocker, not pretend it can execute unsupported work.

### Example Gmail instruction to include in a live ChatGPT approval

"Send the approved application to the verified official recipient using my connected Gmail, subject [exact], body [approved text], with [verified CV Drive file] attached. Confirm actual send status and Gmail message ID. Only after success update my own copied Sheet Application Tracker and the original opportunity row. Otherwise leave status Ready and report what is blocked."

## Success criteria

A successful email application has a valid original posting, confirmed eligibility, official email route, accurate tailored message, required attachments, user approval, confirmed Gmail send and a tracker entry with evidence. **Anything less is not a completed email application.**

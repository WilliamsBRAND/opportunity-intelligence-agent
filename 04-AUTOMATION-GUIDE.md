# Daily scheduled tasks — original five-agent plan

This is the **agreed five-task schedule**, in Nigerian time (`Africa/Lagos`, WAT). It replaces the earlier simplified three-task recommendation. The times below are proposed and **not yet activated**.

| Time (WAT) | Agent | What it does |
|---|---|---|
| **6:00 AM** | Global opportunity researcher | Verify scholarships, fellowships, conferences and leadership / development programmes. |
| **7:00 AM** | Job discovery agent | Find suitable jobs, identify whether applications use email, a form or referral. |
| **8:00 AM** | Startup fundraising researcher | Find OppverseAI grants, accelerators, investors and partners. |
| **10:00 AM** | Application assistant | Prepare personalised applications based on verified opportunities and the real résumé; request approval before any send. |
| **6:00 PM** | Application monitoring agent | Check relevant Gmail threads, identify responses and interviews, update application status, and prepare follow-ups for approval. |

## Each agent's copyable prompt

1. [6 AM development research](prompts/05-GLOBAL-DEVELOPMENT-TASK.md)
2. [7 AM job research](prompts/06-JOBS-TASK.md)
3. [8 AM startup funding research](prompts/07-STARTUP-FUNDING-TASK.md)
4. [10 AM application preparation](prompts/08-APPLICATION-TASK.md)
5. [6 PM inbox and application monitoring](prompts/09-MONITORING-TASK.md)

**Repository link tip:** In GitHub, navigate to the prompt file and choose **Copy raw file** where available. Paste all of it into ChatGPT on your phone. The connected Google Sheet must be **your own copy**, not the owner's original template.

## Initial verification before setting any schedule

1. Confirm your résumé is retrievable from Google Drive and your nationality, qualifications, experience and preferred work locations are accurate.
2. Use [initialization](prompts/01-INITIALIZE.md) to make or manually obtain your personal copy of the Google Sheet.
3. Run a **manual** test for all three research categories and verify that each writes correct rows to the corresponding tab.
4. Prepare **one** application email and confirm the recipient, wording and attachment. If sending a test email, send only to your own address after review.
5. Confirm inbox searching actually works and status updates appear correctly.

## How to schedule from a smartphone

Open ChatGPT on your phone and paste the first corresponding task prompt. Ask ChatGPT to schedule that exact prompt **daily at the specified WAT time**. Confirm that the task appears in your ChatGPT scheduled-task settings and displays the correct time. Enable ChatGPT mobile notifications. Then do the same for the other four tasks, after each one is verified.

**Crucial restriction:** A ChatGPT scheduled task is not guaranteed to support the same Gmail, Google Drive or Google Sheets operations that work in a live conversation. ChatGPT Plus connection status by itself does not prove scheduled writes or email sending work. If a scheduled task cannot retrieve your CV, write to Sheets, or access Gmail, it should **explicitly report the failure** and generate a paste-ready report or draft. Never falsely mark a row Applied/Sent.

Never send applications or follow-up emails without your approval, and never attach the wrong résumé. Automation for discovery does not imply automatic permission to submit applications. If all five schedules cannot be configured simultaneously in your account, prioritise three researchers and run application preparation / monitoring manually on your phone.

## How each researcher logs results

Use the complete [Sheets data dictionary](03-GOOGLE-SHEETS.md) and the scoring method below. Each researcher must search existing rows and prevent duplicates. Hard eligibility gates outrank numerical scores.

| Match component | Maximum |
|---|---:|
| Eligibility | 30 |
| Relevant professional experience | 25 |
| Alignment with career and startup goals | 20 |
| Salary, grant or other benefits | 15 |
| Application feasibility | 10 |
| **Total** | **100** |

80–100 = high priority; 60–79 = manual review; below 60 = low priority. Unmet mandatory requirements = ineligible regardless of score.

## Checking actual operation

Each morning, compare task summaries with the **new rows in your copied Sheet**. Check Sent messages in Gmail when emails are approved. A notification that says a scheduled task ran does not guarantee the spreadsheet was changed. If app actions fail, use the manual phone-only workflow (copy output into Google Sheets and send approved drafts via Gmail mobile), and record the issue rather than claiming full autonomy.

This repository is an operating guide and prompt set, **not** an already deployed autonomous application or a GitHub Actions service.

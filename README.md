# n8n-ai-email-triage-agent
An n8n workflow that classifies job-related emails and drafts replies automatically.

## What it does
- Reads new emails through Gmail Trigger
- Classifies them into 8 categories (Interview, Application Received, Recruiter Outreach, ) using Gemini and the n8n Text Classifier
- Generates reply drafts in Gmail for Interview, Recruiter Outreach, and Application Received emails

## Tech stack
n8n, Google Gemini API, Gmail API, prompt engineering

## Workflow

  <img width="2375" height="1235" alt="Screenshot 2026-12-14 143004" src="https://github.com/user-attachments/assets/94b0b2fa-84ee-4397-b979-d001baa4cc26" />

## How to use
1. Import `email-triage-agent.json` into n8n
2. Add your own Gmail OAuth and Google Gemini credentials
3. Create the Gmail labels used in the workflow
4. Activate the workflow

## Sample output
<img width="2070" height="1032" alt="Screenshot 2026-12-14 143226" src="https://github.com/user-attachments/assets/795c05bb-3f41-404c-aecf-ca38944e33a7" />


## Learnings
- Writing clear category descriptions improves classification accuracy
- Using drafts instead of auto-send keeps replies safe

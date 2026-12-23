# Rollout Studio

A work sample for the **Solutions Engineer (Asia)** role at Talkpush, built by Chirag Kode.

**Live demo:** https://chiragkode.github.io/talkpush-rollout-studio/

The job description asks a Solutions Engineer to map workflows for new rollouts, audit bot conversations, and improve onboarding journeys with cohort data. This tool does a working version of each one, in a single page with no backend.

## What it does

**1. Rollout spec and ROI**
Fill in a new customer's intake: hiring volume, channels (Messenger, WhatsApp, LINE, SMS, web), languages, ATS and screening steps. You get:
- a candidate workflow map (Mermaid, editable in Lucidchart or any Mermaid editor)
- a business case: recruiter hours and screening cost saved, with every assumption shown and editable
- an implementation spec: phases, integration scope, day-one risks (for example WhatsApp template approval, LINE Official Account access, local privacy law for ID collection) and a QA checklist
- a one-click Markdown export for the client kickoff doc

**2. Bot conversation audit**
Paste a transcript and get a quality score with findings and fixes: missing consent notice, no pay or shift info, no route to a human, multiple questions in one message, open questions before knockouts, slow replies, a bot answering in English to a candidate writing in Tagalog or Thai, and the likely drop-off point. Two sample transcripts (weak and strong) are included.

**3. Funnel cohort analysis**
Paste a weekly funnel export as CSV. It shows stage conversion for every cohort and flags any cohort more than 10 points below the stage average, so you can see where a message, schedule or job ad changed.

## Notes
- All figures are sample data or editable assumptions. None of them are Talkpush data.
- Unofficial. Not affiliated with or endorsed by Talkpush.
- Runs entirely in the browser; transcripts and CSVs never leave the page.

## Run locally
Open `index.html` in a browser. The workflow diagram loads Mermaid from jsDelivr; without internet access the tool shows the Mermaid source instead.

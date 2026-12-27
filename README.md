# Itay Job Agent + Weekly Learning Focus

Autonomous n8n workflow built for **AI Quest 1** (**Place-IL Playground**) to streamline tech/student job discovery in Israel, tailor resumes dynamically with Google Gemini, track application status via Telegram & Airtable, and generate a weekly skill-gap learning report.

## Live Demo & Links
- **Live Showcase & Video Demo:** https://itayjobagent1.vercel.app
- **Repository:** https://github.com/itaymichaelin/Itay-Job-Agent

## Repository Contents
- `Itay Job Agent + Weekly Learning Focus.json` — Exported n8n workflow (3 parallel branches).
- `index.html` — Project landing page & showcase.
- `demo.mp4` — Walkthrough video demonstrating the full automation flow.

## Architecture (3 Parallel Branches)
1. **Job Agent & Dynamic CV Tailoring:** Fetches tech/development openings in Israel, filters out senior roles, deduplicates against `Applications_Tracker` in Airtable, scores fit (1–10) against the resume using Google Gemini, and for strong matches (7+) clones a Google Docs resume template, updates summary & tech order, exports a PDF, removes the temporary file, and sends the role, tailored PDF, and recruiter outreach message to Telegram.
2. **Real-Time Status Loop (Telegram Webhook):** Clicking the confirmation button in Telegram triggers a webhook that updates the job status to `Applied` in Airtable.
3. **Weekly Learning Focus:** Aggregates collected job listings weekly, identifies the top 3 high-demand skills missing from the profile, and generates a concise syllabus and mini-project idea logged to `Learning_Tracker` (Airtable) and sent to Telegram.

## Setup Overview
1. Import `Itay Job Agent + Weekly Learning Focus.json` into **n8n**.
2. Connect credentials for **Google Gemini API**, **Airtable**, **Google Docs / Drive**, and **Telegram Bot**.
3. Expose your n8n webhook URL (e.g., via Cloudflare Tunnel) so Telegram callback buttons update Airtable in real time.
4. Activate the workflow and run or schedule according to your needs.

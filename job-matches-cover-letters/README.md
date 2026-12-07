# Job matches and cover letters (n8n)

A job-search tracker in Google Sheets. List your searches in three tabs (job boards with keywords, company websites, career pages). Every morning the workflow collects new jobs from all of them, removes duplicates across boards, scores each new job against your CV with an AI model (via OpenRouter), notes what the ad asks for that your CV doesn't show, and drafts a cover letter for good matches in the language you choose. Nothing is applied for or sent. Every job is a row with a status dropdown that you move forward yourself.

- n8n template library: in review
- Workflow file: [workflow.json](./workflow.json) (Import from URL: https://raw.githubusercontent.com/NanoScrape/scraping-automation-templates/main/job-matches-cover-letters/workflow.json)
- Full guide: [GUIDE.md](./GUIDE.md), every step, setting, tab and error message. The canvas keeps only short notes; the Settings node's notes explain each setting.

![Workflow overview](workflow.png)

## How it works

1. Add your CV as text (or a Google Doc link) in the **Settings** node. Without a CV the run stops before any Apify cost. A Doc link that can't be opened, or an empty Doc, also stops the run with a note in the **Runs** tab.
2. On the first run the workflow creates your Google Sheet with seven tabs: Start here, Jobs, three input tabs with example rows, Job sites (every board with its ID) and Runs.
3. [job-feed](https://apify.com/santamaria-automations/job-feed?fpr=0khfbz&fp_sid=gh-job-matches-cover-letters) runs your searches and returns only jobs it has not delivered before.
4. Your AI model (OpenRouter, default `anthropic/claude-haiku-5.5`) reads the full job ad and gives each new job a 0-100 score and a two-line reason, **dealbreakers** (hard requirements your CV doesn't show: work permit, language level, minimum years, a mandatory certificate, on-site work), up to 3 **cv_gaps** written as advice ("If you have experience with X, name it in your CV"), **keywords_to_mirror** (the ad's exact terms your CV already supports in other words, because screening software matches exact words) and, for good matches, a **tailored_summary** from your CV's facts only. It never tells you to add a skill you don't have. Training places for a qualification you already hold, and helper roles in your own profession, score low. Recruiter ads for a client they don't name are marked in the reason, and when the ad names another employer or place of work than the job board shows, the ad counts (a job too far to commute scores low).
5. Jobs at or above your minimum score that have a description get a cover letter draft in the ad's language, addressed to the contact the ad names, using only facts from your CV; a second AI step checks each draft against your CV. Optional Gmail drafts (off by default, never sent).
6. The Jobs tab gets each run's new jobs best first (**priority** = score x freshness, with **posted_hours_ago**), the employer's own apply link first when job-feed found one (**apply_via**), and **applied_on** / **follow_up_on** (applied + 7 days) for tracking. No job twice: job-feed skips jobs it already delivered, and the workflow skips IDs already in the tab.

## Requirements

- [n8n](https://n8n.partnerlinks.io/rx97o1phofve) (Cloud or self-hosted) with the verified community node `@apify/n8n-nodes-apify`
- An Apify account ([free sign-up](https://console.apify.com/sign-up?fpr=0khfbz&fp_sid=gh-job-matches-cover-letters))
- A Google account (Sheets; optional Docs for the CV and Gmail for drafts)
- An [OpenRouter](https://openrouter.ai) API key with a few dollars of credit (a key without credit fails). Default model `anthropic/claude-haiku-5.5`: in our tests its letters stayed closest to the CV and its dealbreakers and keyword hints listed nothing the CV lacks, about $0.001 per job on the full ad plus about $0.003 per letter (written, then checked against the CV). Cheaper: `deepseek/deepseek-v3.2` (in our test it flagged skills as dealbreakers). `openai/gpt-5-mini`: about 5x the cost. Or swap in your own OpenAI, Anthropic or Gemini node.
- Your CV as plain text or a Google Doc

## How to import

1. Open [n8n](https://n8n.partnerlinks.io/rx97o1phofve) ([n8n Cloud](https://n8n.partnerlinks.io/rx97o1phofve) or self-hosted) and create a new workflow.
2. Use the menu (three dots) > **Import from file** and choose [workflow.json](./workflow.json) from this folder, or **Import from URL** and paste https://raw.githubusercontent.com/NanoScrape/scraping-automation-templates/main/job-matches-cover-letters/workflow.json
3. Install the verified community node `@apify/n8n-nodes-apify` (Settings > Community nodes) if n8n asks for it.
4. Create your credentials: Apify API (free [Apify account](https://console.apify.com/sign-up?fpr=0khfbz&fp_sid=gh-job-matches-cover-letters); the token is in Apify Console > Settings > API & Integrations), Google Sheets (on n8n Cloud you sign in with Google; self-hosted n8n needs a Google OAuth client first, see [n8n's Google credentials guide](https://docs.n8n.io/integrations/builtin/credentials/google/)) and OpenRouter (API key). After **Import from file** or **Import from URL**, n8n adds a credential only to some nodes: open each node with a warning icon once (about 20 nodes) and n8n selects your credential of that type. Click away, then save. Tested on n8n 2.49.7, 2026-11-28.
5. Open the **Settings** node, paste your CV into `cvText` and set `yourName`. Click **Execute workflow** once: it creates your Sheet in your Google Drive and stops, so nothing is searched or charged yet. In the Sheet's **Job boards & keywords** tab, replace the example in row 2 (Software Engineer, DE, Berlin) with your own job title, country and city. Click **Execute workflow** again: this first search looks back 7 days, so you have jobs to read today. Then **Publish** the workflow (daily at 7 AM in your n8n timezone).

## Customization

- Letter language, length and tone: `letterLanguage` (default: the ad's language), `language` (reasons and advice), `letterWords`, `letterStyle`.
- Which jobs get a letter: `minScore`.
- Several cities: add one row per city in the Job boards & keywords tab; each city is its own job-feed run.
- Freshness, volume and cost: `postedWithinDays` (1 = the last 24 hours; 0.6 twice a day, 0.3 every 6 hours, each run pays the boards' per-search fees again), `firstRunDays` (7: the first run, with an empty Jobs tab, looks back a week so you have jobs to read on day 1), `titleFilter`, `minRelevanceScore`, `excludeAgencies`, `maxJobsPerRun`, `maxJobsPerCompany`, `maxCostPerRunUsd`.
- Which boards: [every job-feed board by country, with IDs](../job-feed-platforms.md).
- Optional: Gmail drafts (`createGmailDrafts`), contact and company columns, a webhook for instant results (its trigger node **Apify run finished** ships deactivated, like the Docs and Gmail nodes: right-click > Activate).

Contact data is personal data: use it only in line with the GDPR and your local law. The workflow only creates Gmail drafts (off by default) and never emails anyone.

## Cost

About 0.004 USD per job delivered from job boards at Apify Store prices (checked 2026-11-16); career pages about 0.001 USD per job; company websites about 0.012 USD per job plus 0.01 USD per company. Plus your AI provider's usage.

## Notes

Tested on n8n 2.49.7 (self-hosted) end to end, 2026-11-27: first run, all three input tabs, CV from a Google Doc, Gmail drafts, the daily schedule and a run collected by the next execution. The final build was tested again from a fresh import on 2026-12-07: the first click created the Sheet and stopped, the second ran the example search with the 7-day lookback. The webhook option (`webhookUrl`) needs a public n8n URL and was last tested on n8n 2.35.7 (2026-11-18). Two optional nodes (Read CV from Google Docs, Create Gmail draft) ship disabled so the workflow can be published without those credentials; enable one and connect its credential only when you use it. The webhook trigger (Apify run finished) also ships disabled, so that **Execute workflow** runs the search; activate it only together with `webhookUrl`. Your CV text is sent to the AI provider you connect.

## Contact

contact@nanoscrape.com

---

Links to apify.com and n8n contain our affiliate IDs. Prices are unchanged for you.

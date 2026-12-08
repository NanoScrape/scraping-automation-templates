# Job matches and cover letters: full guide
The workflow's canvas keeps short notes; this is the complete text: every step, setting and error. Start with the yellow note on the canvas.

## Job tracker: new jobs scored against your CV, cover letters drafted (never applies, never sends)
Every morning this workflow collects the jobs posted in the last 24 hours for the searches you list in your Google Sheet, from many job boards, company career sites and job systems at once. Early applications matter: many jobs get most of their applications in the first days. It removes duplicates, scores each new job against **your CV** with your own AI model, lists what to fix before you apply (dealbreakers, missing requirements, the ad's exact keywords your CV already supports) and drafts a cover letter in the ad's language for the good matches. Everything lands in the **Jobs** tab, best matches first, a tracking sheet with a **status** dropdown (To review, Letter drafted, Applied, Interview, Offer, Rejected, No response / ghosted, Not interested) and a follow-up date. It never applies for a job and never sends anything.

**Step by step**
1. Finds (or on the first run creates) your Sheet with 7 tabs and reads the job IDs already in the **Jobs** tab, so every job is scored once, even when another board lists it again.
2. Reads your searches from three input tabs (a row with `active` = no is skipped; empty tabs are fine): **Job boards & keywords** (keywords, country, location, radius, optional board), **Company websites** (job-feed finds the jobs page itself; optional `keywords`, blank = all jobs of the company) and **Career pages** (the page of a known job system such as Greenhouse, Lever or Workday: cheaper; optional `keywords` too).
3. Apify `santamaria-automations/job-feed` runs them: every search is started as its own Apify run **without waiting** and logged in the **Runs** tab. The workflow first collects runs that were still running last time, then checks the new runs every 70 seconds for up to `maxWaitMinutes` (default 30); a run that takes longer stays RUNNING and is collected by the next execution (see **Long runs** below). Optional: a webhook delivers results the moment a run finishes. Newest jobs first, agencies dropped on board searches (`excludeAgencies`), full job text on, only jobs it hasn't delivered to you before. When job-feed finds the job system of a company you gave as a **website**, the workflow adds that career page to **Career pages** by itself (active = yes, `found_from_website` filled). From then on the website row is skipped and the career page is read directly: about $0.001 per job instead of $0.012, and faster.
4. Your AI model reads the full job ad (up to 12,000 characters) and gives each new job, in one call: a 0-100 **score** and a two-line **reason**; **dealbreakers** (hard requirements the ad states and your CV doesn't show: work permit, language level, minimum years, a mandatory certificate, on-site work); up to 3 **cv_gaps**, written as advice ("If you have experience with X, name it in your CV"); **keywords_to_mirror**, the ad's exact terms that your CV already supports in other words ("Kubernetes (CV: K8s)"), because screening software matches exact words; and for good matches a **tailored_summary**, a 2-3 sentence CV summary for this job from your CV's facts only. It never tells you to add a skill you don't have. Training places for a qualification you already hold, and helper roles in your own profession, score low. Recruiter ads for a client they don't name are marked in the reason, and when the ad names another employer or place of work than the job board shows, the ad counts (a job too far to commute scores low). An ad with only a short snippet (under 600 characters) is marked "scored on a short snippet".
5. Jobs at or above `minScore` that have a description get a cover letter draft in the ad's language (`letterLanguage`), addressed to the contact the ad names, else with a neutral greeting. A second AI step then reads each draft against your CV and takes out or narrows anything about you that the CV doesn't support. Jobs without a description are scored from the title only and get no letter (see the **note** column).
6. One row per job, the new rows of each run sorted best first by **priority** (score x freshness): status, priority, score, title, company, location, **posted_hours_ago**, the apply link (**apply_url**, the employer's own page first when job-feed found one; **apply_via** says where it leads), dealbreakers, reason, cv_gaps, keywords_to_mirror, tailored_summary, letter, **applied_on** (you type the date) and **follow_up_on** (filled in as applied_on + 7 days), salary, contract type and workload (when the board states them), the ad's language, contact and company details (when the job ad or company page publishes them), the ad's own link (**job_ad_url**), note. Optional: a Gmail **draft** per drafted letter (never sent). The workflow writes the first status only ("Letter drafted" or "To review") and never changes a row again, so your edits stay.
7. No job twice: job-feed skips jobs it already delivered to you (`onlyNewJobs`, 30 days), and the workflow skips any job whose ID or alias is already in the Jobs tab.

**Setup in detail**
1. **First: add your CV** (the red note on **Settings**). Open **Settings** and either paste your CV as plain text into `cvText`, or put the link of a Google Doc that contains your CV into `cvDocUrl`. Without a CV the run stops before any Apify cost.
2. Install the verified community node `@apify/n8n-nodes-apify` (tested with 0.9.0; install guide: https://docs.apify.com/platform/integrations/n8n). It works on n8n Cloud and self-hosted. Connect your Apify account (credential type Apify API) in the three Apify-facing nodes of the job-feed block: **Start a job-feed run (no waiting)** (an HTTP Request node), **Get the run status** and **Get the jobs**. No Apify account yet? Free sign-up: https://console.apify.com/sign-up?fpr=0khfbz . Your API token is in Apify Console > Settings > API & Integrations.
3. Connect Google Sheets (Sheet and HTTP nodes). On n8n Cloud you sign in with Google; self-hosted n8n needs a Google OAuth client first (n8n's guide: https://docs.n8n.io/integrations/builtin/credentials/google/). On the first run the workflow creates the Sheet `Job matches - NanoScrape` in that account's Google Drive, with 7 tabs: Start here, Jobs, the input tabs Job boards & keywords, Company websites and Career pages (with example rows), Job sites and Runs.
4. Connect OpenRouter in the two **OpenRouter model** nodes (credential type OpenRouter, an API key from https://openrouter.ai; add a few dollars of credit there first, a key without credit fails; one key gives you models from Anthropic, OpenAI, Google, DeepSeek and others). Default model: `anthropic/claude-haiku-5.5`, picked in a test of four models on the same CV and jobs: its letters stayed closest to the CV and its scores barely changed between runs, at about $0.001 per job. Alternatives (type the name into the **Model** field of both nodes): `deepseek/deepseek-v3.2`, cheaper (about half), its scores bunch closer together; `openai/gpt-5-mini`, the sharpest scores (clearest about jobs that don't fit), about 5x the cost and slower. Prefer your own OpenAI, Anthropic or Gemini key? Replace both nodes with that provider's chat model node.
5. In **Settings** also set `yourName` (it signs your letters; the run stops while it still says YOUR NAME), `language` (the language of the reasons and advice, any language name; default English), `letterLanguage` (default: the ad's language), `minScore`, and optionally `letterStyle`, `letterWords`, `titleFilter` and `minRelevanceScore`. The notes of the Settings node give examples (also in **Settings explained** below). If you use `cvDocUrl`, connect Google Docs in **Read CV from Google Docs**.
6. Click **Execute workflow** once: it creates the Sheet and stops there, so nothing is searched or charged yet (the **Runs** tab says what to do next). Open the Sheet and replace the example in row 2 of **Job boards & keywords** (Software Engineer, DE, Berlin; the other examples are set to `active` = no) with your own search. Click **Execute workflow** again: this first search looks back `firstRunDays` (7) days.
7. Optional: Gmail drafts (`createGmailDrafts`, see **Optional: Gmail drafts** below) and the webhook fast path (`webhookUrl`, see **Faster results with a webhook** below). Both are off by default and need no extra account. Their nodes (**Read CV from Google Docs**, **Create Gmail draft (never sends)**, **Apify run finished**) ship deactivated: n8n only lets you activate a workflow when every active node has its credential. To use one, right-click the node > **Activate** and connect the credential.
8. Times (`found_at`, the 7 AM schedule) use your n8n timezone (Settings → Timezone). When the results look right, **Publish** the workflow (n8n 2.x; older versions call it activate).
9. Faster: twice a day, add a second time (for example 19) in **Every day at 7 AM** and set `postedWithinDays` to 0.6. Every 6 hours: set the trigger to an hours interval of 6 and `postedWithinDays` to 0.3 (fractions of a day work). Each run pays the boards' per-search fees again (Indeed, for example, bills each results page), and a board bills the rows it returns again even when job-feed skips them as already delivered, so check **charged_usd** in the **Runs** tab after the first day.

**The input tabs**
- **Job boards & keywords:** `keywords` (several in one cell: separate with commas), `country` (a code job-feed has a country preset for: 38 countries, e.g. CH, DE, AT, UK, US, FR, ES, IT, NL, PL; see the full list below), `location`, `radiusKm`, `platform` (optional job-feed board ID, e.g. `linkedin`; blank = job-feed's default boards for the country; for countries without a preset, or to search worldwide, set `platform` to `linkedin` or `indeed`; a filled platform searches only that board and ignores `country`). Rows with the same country, location, radius and platform are sent together as one search. Board IDs per country: **Tab: Job boards & keywords** below and the full list (link below).
- **Company websites:** `website`, optional `keywords` (comma-separated). Blank keywords = all jobs of that company (still capped by `maxJobsPerCompany` and `maxJobsPerRun`); filled = only jobs matching them. job-feed looks for the company's jobs page itself (about $0.012 per job, slower). Found the company's job system? It is copied to **Career pages** automatically (see step 3).
- **Career pages:** `career_page_url` of a company on a known job system (the **Career pages** examples show Greenhouse, Lever, Workday, Personio, SmartRecruiters, Ashby and Recruitee), optional `company` label, optional `keywords` (as for websites), `found_from_website` (filled in by the workflow for rows it added; leave empty for rows you add yourself). About $0.001 per job and fast. An automatically added row can be turned off with `active` = no: the website is then read again.
- **Runs:** written by the workflow, one row per Apify run (started_at, search, mode, status, jobs, charged_usd, run_url, collected_at, note). Open `run_url` for the run in Apify Console. `charged_usd` is what that run itself charged (pay-per-event price x events). job-feed starts its own sub-runs (one per job board / company reader); those are billed as separate runs and show up in Apify Console > Runs. The full total is in Apify Console > Billing.
- **Fair caps:** company websites and career pages run as separate job-feed runs (one per keyword set). Each company gets up to `maxJobsPerCompany` jobs; `maxJobsPerRun` caps the job-board searches (a company run's total is `maxJobsPerCompany` x its number of companies, so no company is starved).
- The keywords of the first tab are **not** used for company websites and career pages (a keyword in one language would hide a company's jobs in another). Rows with the same keywords share one job-feed run.

**Contact data:** `contact_*` and `company_*` columns hold what the job ad or company page publishes (first contact; extra emails and phones joined with commas); blank when not published, never guessed. Contact data is personal data: use it only in line with the GDPR and your local law. The workflow only creates Gmail drafts (off by default) and never emails anyone. `includeContactData` (default true) asks job-feed for recruiter contacts. `includeCompanyDetails` (default false) adds one extra company-page fetch per unique company: job-feed has no event of its own for it, but its sub-actors may bill for it, so check your Apify bill before leaving it on.

**Privacy:** your CV text is sent to OpenRouter and the model's provider (Anthropic for the default model), or to the AI provider you connect instead. Use a CV without data you don't want to share.

**Tested on** n8n 2.49.7 (self-hosted) end to end with job-feed 0.9.210, 2026-11-26 (first on 2.35.7, 2026-11-18).

**Cost** (Apify Store prices, checked 2026-11-16): about $0.004 per job delivered from job boards (our tests: 25 jobs ≈ $0.11, 98 jobs ≈ $0.38). A career page on a known job system costs about $0.001 per job, a company website about $0.012 per job plus $0.01 per company (job-feed README). `postedWithinDays`, `maxJobsPerRun` and `maxJobsPerCompany` keep it small. Plus OpenRouter usage: one call per new job and two per letter (written, then checked against your CV); with the default model about $0.001 per new job for the score on the full ad (about 2,800 tokens), plus about $0.003 per letter, written and checked (our tests, 2026-11-28: $0.0022 to $0.0032).

**Limits**
- Coverage: 139 job boards, 38 countries with a country preset (the `country` column), plus international and remote boards and 41 job systems read from career pages (generated from job-feed 0.9.210; full list: https://github.com/NanoScrape/scraping-automation-templates/blob/main/job-feed-platforms.md). For any other country set `platform` to `linkedin` or `indeed`. How many jobs you get still varies a lot by country and keyword.
- `posted_hours_ago` is about: boards that give only a date count from midnight UTC, some boards refresh the date when a job is reposted, and a job without a date counts from when job-feed first saw it.
- Reasons and letters can be written in any language your AI model writes well. Check the result, especially for less common languages.
- Not every job board gives a full description, salary, contract type, workload or posting date; those cells stay blank, never estimated.
- job-feed remembers which jobs it already delivered to your Apify account for the same search, so a second workflow (or a manual run) with the same settings only gets jobs the first one hasn't seen.
- No search covers every job; duplicates across boards are caught by job ID and aliases, not perfectly.
- Some company websites can't be read (job pages that need a browser, or none found); those give no rows.
- If a job-feed run fails, is aborted or times out, its **Runs** row gets that status and a note with the run link; the other searches continue. A run that takes longer than `maxWaitMinutes` stays RUNNING and is collected by the next execution, so run the workflow on a schedule shorter than your Apify data retention (see **Long runs** below).
- The letters, summaries and keyword hints are drafts from your CV. Read and fix every one before you use it, and only use a keyword when it is true for you. Nothing is sent or submitted.

## Your CV as a Google Doc
Put it into a Google Doc in the same Google account as your n8n Google credential and paste the Doc's address into `cvDocUrl` (a PDF or Word file: open it with Google Docs first). Then right-click the node **Read CV from Google Docs** > **Activate** and connect Google Docs. `cvDocUrl` wins over `cvText`.
Tip: leave out personal data you don't want to send to the AI provider (home address, phone, date of birth).

## What each part of the workflow does
**1 · Set up the Sheet**
Looks for a Google Sheet called `sheetName` in your Drive. On the first run it isn't there, so the workflow creates it with **7 tabs**, header notes (hover a header) and dropdowns:
- **Start here**: what each tab is for and what happens on a run.
- **Jobs**: your results, one row per job. **status** is your dropdown (To review, Letter drafted, Applied, Interview, Offer, Rejected, No response / ghosted, Not interested); **score** is coloured (green 70+, amber 40-69, grey below 40).
- **Job boards & keywords**, **Career pages**, **Company websites**: your searches, with tested example rows (`active` = no skips a row).
- **Job sites**: every job-feed board with its ID; the `platform` dropdown reads from it.
- **Runs**: one row per Apify run, plus input problems (no CV, unknown board) with a note.

The workflow only adds rows; your status and notes stay. Later runs find the Sheet by name. Rename it in Drive? Change `sheetName` too.

**2 · Read your CV and your searches**
Your CV comes from Settings (`cvText`, or a Google Doc in `cvDocUrl`). **No CV:** a STOPPED row in the Runs tab says what to do, and nothing is started.
Then the input tabs are read: **Job boards & keywords**, **Career pages**, **Company websites**, plus **Runs** (to collect runs that were still going). `active` = no skips a row; empty tabs are fine.

**3 · Start one job-feed run per search**
Rows with the same country, location, radius, board and title_filter share one run; company pages run separately. Every run: newest first, jobs of the last `postedWithinDays`, agencies dropped (`excludeAgencies`), only jobs job-feed has not delivered to you before (`onlyNewJobs`), at most `maxJobsPerRun`, cost cap `maxCostPerRunUsd`.
Runs start **without waiting**; each gets a row in the Runs tab. A row that can't be used (unknown board or country, no keywords) is skipped with a **SKIPPED** row and the reason; the other searches still run.

**4 · Wait, then collect the jobs**
The runs are checked every 70 seconds for up to `maxWaitMinutes` (default 30). A finished run's jobs are read, then it is marked collected (never read twice). A run that is still going stays **RUNNING** in the Runs tab and is collected by the next execution; a failed run gets a note.
Jobs already in your Sheet are dropped, also when the same job comes from another board (job ID + aliases). No new jobs: the execution ends here.

**5 · Score each new job against your CV (AI)**
One AI call per new job on the full ad: score 0-100, reason, **dealbreakers**, up to 3 **cv_gaps**, **keywords_to_mirror** (the ad's exact terms your CV supports in other words), a **tailored_summary** for good matches (CV facts only) and the ad's language. The score follows the role's main work, not shared tools: a role whose main work your CV doesn't show (for example test automation or data science for a data engineer) scores below 50, and a hard requirement you don't meet caps it at 60.
Default model `anthropic/claude-haiku-5.5`. To change it, edit both OpenRouter model nodes: `deepseek/deepseek-v3.2` costs about half, but in our test it listed skills as dealbreakers and named a keyword the CV doesn't have; `openai/gpt-5-mini` about 5x the cost and slower.

**6 · Draft a letter for the good matches**
Only for jobs ≥ `minScore` with a description, in the ad's language (`letterLanguage`), addressed to the contact the ad names, else a neutral greeting. The prompt forbids claims that aren't in your CV (no invented skills, employers, degrees or numbers), and a second AI step reads each draft against your CV and takes out or narrows any statement about you that the CV doesn't support; gaps become concrete items in square brackets in that language, like [start date] or [Eintrittsdatum]. Still check every letter.

**7 · Write to the Jobs tab (optional Gmail drafts)**
One new row per job, each run's new rows best first (**priority** = score x freshness: full score for jobs under 24 hours old, a quarter less per extra day). Rows are only added, never rewritten. Status is **Letter drafted** or **To review**; you change it with the dropdown as you apply, type **applied_on**, and **follow_up_on** shows the date a week later. Long cells are clipped to one line: click a cell to read the full letter or the **cv_gaps** advice. Technical remarks go to **note**; **detected_career_page** is explained in the career page note. You apply yourself.

## Settings explained
Change the first five; the rest have defaults.
- `cvText` / `cvDocUrl`: your CV (see Step 1). `cvDocUrl` also needs the node **Read CV from Google Docs** activated.
- `yourName`: closes every letter.
- `language`: the language of the reasons, dealbreakers and advice. Any language name: English (default), German, French, Spanish, Italian, Dutch, Portuguese, Polish, Japanese. It does not have to match the job ad or your CV.
- `letterLanguage` (default `same as the job ad`): letters and summaries in the ad's language. Or a fixed language, for example `English`.
- `minScore` (default 60): jobs scoring at least this get a letter. 60 includes good jobs with one requirement you don't fully meet (for example a language level or a year less experience); 70 or 80 = fewer, stronger matches. Below 60 most letters go to jobs that don't fit.
- `letterStyle` (default empty, optional): extra instructions for the letter. Examples: `formal, Sie-Form, Swiss spelling with ss` or `British English, warm tone`.
- `letterWords` (default 180-250): target length of a letter, for example `120-180` for a short one.
- `postedWithinDays` (1): only jobs posted in the last 24 hours, for a daily run. Fractions work: 0.6 for twice a day, 0.3 for every 6 hours (see the full guide, Setup step 9).
- `firstRunDays` (7): on the first run (no job in the Jobs tab yet) the workflow looks back this many days instead, so you have jobs to read on day 1; `maxJobsPerRun` still caps it, and the Runs tab says "first run: last 7 days". 0 = off.
- `titleFilter` (empty = off): only job titles containing one of these words, before any AI cost. Examples: `engineer, developer` or `Product Manager, Product Owner`.
- `minRelevanceScore` (0 = off, 0-100): job-board titles that match your keywords poorly are dropped by job-feed. Examples: `40` drops clear mismatches, `70` keeps only close titles.
- `excludeAgencies` (true): recruitment agencies are left out of job-board searches. Set false to keep them (agencies often list jobs the company doesn't post itself).
- `maxJobsPerRun` (50) and `maxJobsPerCompany` (20): keep cost small. `maxJobsPerRun` caps each job-board search; each company gets up to `maxJobsPerCompany` (company runs: that times the number of companies, never starving one).
- `includeContactData` (true): asks for recruiter contacts. `includeCompanyDetails` (false): one extra company fetch per unique company, sub-actors may bill for it; switch on only if you need company email/phone/LinkedIn.
- `createGmailDrafts` (false; also activate the node **Create Gmail draft (never sends)** and connect Gmail), `draftSubject` ("Application: {title}"; {title} and {company} are replaced; write it in your language), `maxDraftsPerRun` (10): optional Gmail drafts, never sent, CV not attached.
- `maxWaitMinutes` (30): longest time one execution waits for runs. `apifyRunTimeoutMinutes` (240): Apify's own limit per run. `maxCostPerRunUsd` (0.5): cost cap per Apify run (a budget setting, not a guaranteed hard stop).
- `webhookUrl` (empty = off): see **Faster results with a webhook** below.
- `sheetName`: name of your Google Sheet in Drive (created on the first run).

The search itself (keywords, country, location) is in the Sheet tab **Job boards & keywords**.

## If something goes wrong
- **"cvDocUrl is set: activate the node 'Read CV from Google Docs'":** that node is deactivated by default. Right-click it > Activate, then connect Google Docs (or empty `cvDocUrl` and use `cvText`).
- **gmail_draft says "Gmail node is off":** **Create Gmail draft (never sends)** is deactivated by default. Right-click it > Activate, then connect Gmail.
- **Activating the workflow fails with a missing credential:** a workflow can only be activated when every active node has its credential. Optional nodes (Google Docs, Gmail drafts) are deactivated by default.
- **"Google could not open the Doc in cvDocUrl" / "The Google Doc in cvDocUrl has no text":** the run stops before any Apify cost. Check the link and that the Google account of your Google Docs credential can open the Doc, or that the Doc has your CV in it.
- **No CV yet:** the run stops at **Get the CV text** before any Apify cost. Paste your CV as plain text into `cvText`, or put a Google Doc link into `cvDocUrl` (see Step 1).
- **An Apify run fails** (bad input, timeout): the start retries once; a failed run gets its status and a note in the **Runs** tab and nothing is written to Jobs for it.
- **Runs still RUNNING after the wait:** normal for long runs. The next execution collects them (Runs tab, `collected_at`). The node's **Max cost per run** is a budget setting; set `maxJobsPerRun` and `postedWithinDays` to keep runs small.
- **Nothing happens after "Build the searches":** all rows in the three input tabs are empty or `active` = no. Add a row.
- **A row needs a country or a platform:** the run stops with that message before any Apify cost; fix the row in **Job boards & keywords**.
- **No new jobs today:** the workflow ends after **Keep only new jobs**; no AI calls.
- **The AI answer isn't valid JSON:** the job gets score 0 and the raw answer as reason, so you can see it.
- **Duplicates:** each job is written once by `job_id`; IDs of the same job on other boards are stored in `job_id_aliases` and skipped later. The apply link (without tracking parameters, trailing slash or /apply) is stored there too as `url:...`, so the same job found through a company website and through its career page is written once (rows from older builds have no `url:` key).
- For the daily schedule, set an error workflow in **Workflow settings** to get notified.

## Long runs: nothing waits for hours
Apify runs are **started without waiting** and logged in the **Runs** tab of your Sheet (started_at, search, mode, status, jobs, charged_usd, run_url, collected_at, note).

1. **Collect first:** runs still marked RUNNING from an earlier execution are checked. A finished run is read and processed, then marked SUCCEEDED with `collected_at`: a run is never processed twice. FAILED, ABORTED or TIMED-OUT runs get that status and a note.
2. **Start:** new runs for this execution all start at once. A search whose previous run is still RUNNING is not started again (no double cost).
3. **Wait:** every 70 seconds the runs are checked, for at most `maxWaitMinutes` (default 30). A run that is not finished by then stays RUNNING and is collected by the next scheduled execution or manual run.

Waits longer than 65 seconds are stored in n8n's database, so an n8n restart does not lose a run: it is still in the Runs tab.

**Keep your schedule shorter than your Apify data retention.** A run's results live in an unnamed dataset. Apify keeps unnamed storages according to your plan: on the Free plan your 10 most recent runs are kept for 4 months, on paid plans the period is set in your billing settings (docs.apify.com/platform/storage/usage). Run the workflow more often than that.

**Where to see every run:** the **Runs** tab (open `run_url`), Apify Console > Runs, and n8n > Executions.

**About `charged_usd`:** it is what the run itself charged (pay-per-event price x events). job-feed starts its own sub-runs (one per job board / company reader); those are billed as separate runs and show up in Apify Console > Runs. The full total is in Apify Console > Billing.

**Faster than waiting:** set `webhookUrl` (see the webhook note). Without it, scheduled collection still works.

## Tab: Job boards & keywords
**What it is for:** searching job boards (LinkedIn, Indeed, national boards) by job title.
**Use it when:** you don't know the companies yet, you just want every new job for a title.
**Example row:** `Software Engineer | DE | Berlin | 25 | (blank) | yes`
**Columns:** `keywords` (job titles, several separated by commas), `country` (a code like CH, DE, UK, US), `location`, `radiusKm`, `platform` (blank = the usual boards of that country; a board ID = only that board; `linkedin` or `indeed` work worldwide, then `country` is not needed), `active` (yes = used, no = skipped).
**Cost and speed:** about $0.004 per job. All searches start together; in our tests a search took one to two minutes.
**Boards per country** (the Tier 1 boards a `country` runs; Indeed, Glassdoor and LinkedIn are added in every country):
- `CH` Switzerland: `arbeit-swiss`, `jobs-ch`, `jobscout24-ch`
- `DE` Germany: `arbeitsagentur-de`, `jobware-de`, `meinestadt-de`, `stellenanzeigen-de`, `stepstone-de`
- `AT` Austria: `ams-at`, `karriere-at`, `stepstone-at`
- `UK` United Kingdom: `nhs-jobs`, `reed-uk`
- `US` United States: `usajobs-us`, `wellfound-us`, `workatastartup-us`
- `FR` France: `france-travail`, `welcome-to-the-jungle`, `hellowork-fr`
- `NL` Netherlands: `werk-nl`, `nationale-vacaturebank-nl`
- `ES` Spain: `infojobs-es`, `sepe-es`
- `IT` Italy: `subito-it-jobs`
- `PL` Poland: `pracuj-pl`, `justjoinit`, `nofluffjobs-eu`
All 139 boards with their IDs, 38 country presets, international and remote boards and the supported job systems: https://github.com/NanoScrape/scraping-automation-templates/blob/main/job-feed-platforms.md

## Tab: Career pages
**What it is for:** the jobs page of a company on a known job system (Greenhouse, Lever, Workday, Personio, SmartRecruiters, Ashby, Recruitee).
**Use it when:** you know the address (see "How to find a company's career page"), or the workflow already found it for you.
**Example row:** `https://jobs.lever.co/spotify | Spotify | (blank) | (blank) | yes`
**Columns:** `career_page_url`; `company` (a label, optional); `keywords` (optional, blank = all jobs); `active` (yes/no); `found_from_website` (filled in by the workflow for rows it added from a website; leave empty for your own rows).
**Cost and speed:** about $0.001 per job and fast.
**Rows added automatically** come from the Company websites tab. Turn one off with `active` = no and the website is read again.

## Tab: Company websites
**What it is for:** watching specific companies. You only paste the website; job-feed finds the jobs page itself.
**Use it when:** you know the companies but not their job system.
**Example row:** `https://www.swisscom.ch | (blank) | yes`
**Columns:** `website`; `keywords` (optional, comma-separated: blank = all jobs of that company, filled = only matching jobs); `active` (yes/no).
**Cost and speed:** about $0.012 per job plus $0.01 per company, and slower, because job-feed has to find and read the page.
**Automatic hand-over:** when job-feed finds the company's job system (the **detected_career_page** column in **Jobs**), the workflow adds it to **Career pages** (`active` = yes, `found_from_website` = this website). From the next run this row is skipped and the career page is read directly: about $0.001 per job and fast. Set that Career pages row to `active` = no to read the website again.

## How to find a company's career page
Three ways, easiest first:
1. **Just the website.** Put the company's website in **Company websites**. job-feed finds the jobs page itself.
2. **Copy the link.** Open the company's site, scroll to the footer, click "Careers", "Jobs" or "Karriere", copy that address from the browser and paste it into **Career pages**.
3. **Search it.** Google `site:boards.greenhouse.io <company>`, or `site:jobs.lever.co <company>`, `site:jobs.ashbyhq.com`, `site:apply.workable.com`, `site:jobs.smartrecruiters.com`, `site:myworkdayjobs.com <company>`, and paste the result.

**Why bother with Career pages?** A page on a known job system is read directly: about $0.001 per job instead of about $0.012 (job-feed README).

**Let the workflow tell you.** When job-feed reads a company from **Company websites** and finds its job system, the **detected_career_page** column in the **Jobs** tab shows that address (job-feed's `ats_url`, or `career_page_url` from the website reader). The workflow then adds it to **Career pages** by itself (`active` = yes, `found_from_website` filled in), so the next runs read it directly. Not every company gets one: job boards and companies whose job system job-feed doesn't recognise leave it empty.

## Optional: Gmail drafts
Off by default (`createGmailDrafts` = false): no Gmail account is needed. When on, each job with a drafted letter and an email (contact_email, else company_email) gets a Gmail **draft**. Nothing is ever sent. The CV is not attached: attach it yourself before sending.
`draftSubject` replaces {title} and {company}; write it in your own language. `maxDraftsPerRun` caps drafts per run. The Jobs column `gmail_draft` shows "draft created" or "no email". To use it: set createGmailDrafts to true, right-click the node **Create Gmail draft (never sends)** > **Activate** (it is deactivated by default, so the workflow can be activated without a Gmail credential), then connect your Gmail account in it. If the node stays off, `gmail_draft` says so.
Contacts are what the job ad or company page publishes. Contact data is personal data: use it only in line with the GDPR and your local law. The workflow only creates Gmail drafts (off by default) and never emails anyone.

## Faster results with a webhook (optional)
Apify can call this workflow the moment a run finishes. The **Apify run finished** node is a second trigger for that. It ships deactivated, so that **Execute workflow** runs the search instead of waiting for a webhook: right-click it > **Activate** first.
- **n8n Cloud:** open the **Apify run finished** node, copy its **Production URL**, paste it into `webhookUrl` in Settings, and **activate** the workflow.
- **Self-hosted:** needs a public HTTPS URL (Cloudflare Tunnel or a reverse proxy; set n8n's `WEBHOOK_URL`). localhost alone cannot receive Apify webhooks.
- Leave `webhookUrl` empty to skip this: every run is still collected by the schedule (and the workflow then waits up to `maxWaitMinutes` for runs it started).

With `webhookUrl` set, the workflow does not wait: it starts the runs and ends. The webhook (or the next schedule) collects each result once. A webhook for a run that is not in the Runs tab is ignored.

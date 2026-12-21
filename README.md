# Twin Panel

Version 0.4.0

**Prepare for a real job with a panel built from it.** Share a job posting, in any form, and your resume if you like. Twin Panel works out what the role really needs, checks it against your experience, researches the company, and then gives you what you ask for: a fit report, a guide to the likely questions, a study plan, or a live mock interview with two interviewers, a Technical Lead and a Hiring Manager.

Twin Panel reads only what it's allowed to read, keeps your resume inside your own conversation, and stores nothing itself.

## What it does

| Skill | What happens |
|---|---|
| **Intake** | Reads the job and your background in whatever form they arrive: a link to the employer's careers page, pasted text, a PDF or Word file, a screenshot, or just "Data Analyst at Swiggy". No resume? It offers a 3-question quick profile, or works from the job alone. If you don't say what you want, it offers the menu below |
| **Fit report** (role analyzer) | Decodes what the role really needs (weighted requirements, the real level, the problems the team is hiring to solve), weighs your evidence against it, predicts what a skeptical interviewer will press on, and builds a prep pack: a story bank, an honest plan for each gap, and questions to ask the panel |
| **Company intel** | Researches the company's priorities, recent news, tech stack, and the interview process and question themes candidates report. Cross-checks the sources, rates its confidence, and turns the findings into interview angles. Falls back to common patterns for the role when little is published |
| **Question guide** | 15 to 20 likely questions grouped by round, starting with the top 10 to prepare. Each shows why it's asked, how likely it is and why, what a strong answer must show, and your best material for it. Saves as a downloadable prep sheet |
| **Learning plan** | Ranks the topics that matter most for this role and for you, fits them into the time you have, and gives each a practice exercise, a "done when" check and verified resources: free first, paid ones labelled |
| **Mock interview** | Runs the panel one question at a time. Every question is anchored to a requirement, to your experience or a gap, and to the company. The panel probes with follow-ups, scores each answer against a rubric quoting your own words, and ends with a verdict per requirement and a practice plan |

In the mock interview, choose **practice mode** (feedback after every answer, including a stronger answer built from your own experience) or **real-interview mode** (no hints, full debrief at the end).

## What it does that a plain chat doesn't

| A plain "interview me" chat | Twin Panel |
|---|---|
| Works best with tidy input | Turns any input into the same structured view first, and tells you what it's working from |
| Treats every line of the posting the same | Weighs each requirement by the posting's own signals and reads the real level behind the title |
| Matches keywords | Rates the evidence behind each claim (proven, shown or only listed) and predicts what an interviewer will doubt |
| Asks questions from a generic list | Tests every question: if it would work for another candidate or another company, it is rewritten |
| Lists questions | Ranks them by likelihood and says why, using the posting, candidate reports and, with the Indeed connector, similar postings |
| Accepts the first answer | Probes with follow-ups, the way real panels decide |
| Gives encouraging, general feedback | Scores against a rubric, quotes your answer as evidence, and refuses an 8 or more without it |
| Suggests generic courses | Builds a plan that fits your time, for this role's tools, with links checked live |
| Ends with an average score | Shows which critical requirements you proved, a verdict from each interviewer, your recurring habits and a practice plan |

## What Twin Panel won't do

- Apply for jobs, or contact employers or recruiters for you
- Open job boards such as LinkedIn or Naukri, or open pages on review sites such as Glassdoor. It uses what their search results show instead.
- Store your resume or your answers (it saves a document only if you ask)
- Use personal details such as age, gender, marital status, religion or caste
- Look up named interviewers or recruiters
- Invent experience, numbers or company facts
- Predict whether you'll get the job, or speak for any employer

## Try it

Start a chat in Claude and say something like:

- "Here's the job link and my resume. Interview me." (attach your resume)
- "How well do I match this role?" (paste the job description)
- "What questions will they ask for this job? I don't want a mock interview."
- "My interview is in 10 days. What should I study?"
- "Data Analyst at Swiggy, Bangalore. Help me prepare."

To start a skill directly, type **/** in the message box and pick a Twin Panel skill.

During the interview, type **hint** (practice mode only), **skip**, **pause** or **end interview** at any time.

## Install

Add Twin Panel from claude.ai or the Claude desktop app. Once it's on your account, it also works in the Claude mobile apps and in Claude Code.

**From GitHub:** on the Plugins page, select **Add**, then **Add marketplace**, and paste `https://github.com/Saumoh12/twin-panel`. Then install Twin Panel from it.

**From a zip:** on this repository's page, select **Code**, then **Download ZIP**. On the Plugins page, select **Add**, then **Upload plugin**, and choose the zip.

**In Claude Code:**

```
claude plugin marketplace add Saumoh12/twin-panel
claude plugin install twin-panel@twin-panel
```

## Where it works

| App | Works? |
|---|---|
| Claude chat on the web, in the desktop app and in the mobile apps | Yes. Add it from the web or the desktop app; it then appears on your phone too |
| Cowork in the desktop app | Yes |
| Claude Code | Yes, with slash commands such as `/twin-panel:mock-interview` and `/twin-panel:question-guide` |

On Team and Enterprise accounts, your organization's Owner decides which plugins members can add.

## How Twin Panel reads job pages

Twin Panel reads only what it's allowed to read:

- **Always**: what you paste or upload, such as the job description as text, a PDF or a screenshot.
- **Yes**: the employer's own careers pages and hiring pages, company websites and reports, and official connectors such as Indeed's.
- **Never**: job boards such as LinkedIn and Naukri, whose terms don't allow automated reading. Twin Panel doesn't open their links. It takes the title and company from the link, looks for the same job on the employer's own site, and otherwise asks you to paste the description.
- **Search results only**: review sites such as Glassdoor and AmbitionBox, for what candidates report about interviews. Twin Panel never opens their pages.

## Connectors (optional)

Twin Panel works without any connector: it uses Claude's built-in web search, so keep web search turned on.

Connecting Parallel Search makes it better at reading employers' career pages, researching companies and finding learning resources. It's free, needs no account, and you connect it only once, from the plugin's **Connectors** tab on the Plugins page. In Claude Code it connects by itself and asks once before its first use. It follows the same rules above: it never opens job boards or review sites. If you've already added Parallel Search from Claude's connector directory, you can skip connecting it here; connecting both gives Claude duplicate search tools.

| Connector | Needed? | What it adds |
|---|---|---|
| Parallel Search | Optional; bundled, free, no account | Reads employers' career pages, searches deeper for company facts and interview reports, and finds learning resources |
| Indeed | Optional; your own Indeed account | Reads Indeed job links, and compares similar postings to find the core requirements for the role |
| Crunchbase | Optional; your own Crunchbase account | Company size, funding, industry and competitors |

## Data and privacy

- Your resume stays in your own conversation. It is never sent to search tools or connectors; only job links, the hiring company's name, role titles, locations and study topics are. Names of past employers, clients or projects from your resume are never sent.
- Searches through Parallel Search go to Parallel, under its [privacy policy](https://parallel.ai/privacy-policy) and [customer terms](https://parallel.ai/customer-terms). Searches through Indeed or Crunchbase go to those services, under your own account.
- If you ask the learning plan to add study blocks to your calendar or reminders, only the study topics, dates and times go to your own calendar or reminders app.
- Claude's own memory settings still apply to these chats. To keep a prep session out of memory, turn Memory off for that chat from the **+** menu before you start.
- Twin Panel stores nothing itself. A prep sheet or study plan is saved as a document only if you ask, in your own account, and without your contact details.
- It summarizes what it finds in its own words and links to the sources; it doesn't copy job postings or reviews.
- It never uses personal details such as age, marital status, religion or caste in its analysis, questions or scoring.
- Candidate reports are treated as signals ("candidates report..."), not promises of what will be asked.

## Limits

- Twin Panel can point out common signs of a job scam, such as a fee, a request for ID documents before an interview, or contact only by WhatsApp. It can't verify that a job or employer is genuine. Check the role on the company's own careers site before you share documents or pay anything. Decisions about applying, sharing information or paying are yours.
- Practice scores and verdicts come from the practice session, not the real interview, and don't predict its result.
- Company research comes from public sources and may be incomplete or out of date. Each brief links its sources so you can check them.

## Acknowledgements

Thanks to [Parallel](https://parallel.ai) for Parallel Search (free web search and page reading), and to [Indeed](https://www.indeed.com) and [Crunchbase](https://www.crunchbase.com) for the connectors used when you've connected them; built for [Claude](https://claude.ai) on the open Agent Skills and MCP standards, as an independent project not affiliated with or endorsed by Anthropic, Parallel, Indeed or Crunchbase, whose names and trademarks belong to their owners.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Saurabh Nemade.

Built by Saurabh Nemade ([github.com/Saumoh12](https://github.com/Saumoh12)).

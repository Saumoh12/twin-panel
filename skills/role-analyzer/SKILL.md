---
name: role-analyzer
description: >
  This skill should be used when the user wants a fit report for a job: how well
  they match it and what to prepare, for example "analyze this job for me", "how
  well does my resume match this role", "am I a fit for this", "what are my gaps",
  "prep me for this interview", or when another twin-panel skill needs the role
  decoded. It decodes what the role really needs, weighs the candidate's evidence
  against it, predicts what a skeptical interviewer will probe, and builds a prep
  pack and an interview plan. It also works with no resume, in job-only mode.
metadata:
  version: "0.4.0"
---

# Role Analyzer

Turn a job posting and a resume into a sharp, evidence-based read of the candidate's fit, and a plan for the interview. The aim is what a strong recruiter and a hiring manager would see together, not a keyword match.

## 1. Get the cards

If the conversation doesn't yet have a role card and a candidate card, follow the intake skill first. It reads the job and the candidate in whatever form they arrived, and offers a quick profile when there is no resume.

## 2. Know the mode

The candidate card decides the mode. Say which one you're in.

| Mode | Candidate card | What changes |
|---|---|---|
| **Full** | A resume | Everything below |
| **Quick profile** | The 3 answers from intake | Evidence is marked "self-reported". A project counts as Proven only if a result was given. Keep the skeptical read to what the answers show |
| **Job-only** | None | Skip steps 4 and 5. Instead, for each Critical requirement, say what evidence interviewers will look for. Turn the story bank into "stories to prepare" prompts, skip the gap plan, and anchor the interview plan to requirements and the company. End by offering the quick profile for a full fit report |

## 3. Decode the role

Follow `references/jd-decoding.md`. Produce:

- **Weighted requirements**: each requirement rated Critical, Important or Nice, using the posting's own signals (placement, repetition, "must", years attached). Keep the posting's own terms, such as "Power BI" or "stakeholder management".
- **Real level**: the seniority the work implies, from years, verbs ("support", "own", "lead", "define") and scope, which can differ from the title.
- **The real job**: the 2 or 3 underlying problems the team is hiring to solve, each with the phrase in the posting that suggests it. Mark these as inferred.

**Market check (only when the Indeed connector is connected):** use its `search_jobs` tool for the same title and location, read 3 to 5 similar postings, and note the requirements that appear in most of them. A requirement that is common across the market and Critical here is a near-certain interview topic. Describe the pattern in your own words; never reproduce the other postings.

## 4. Weigh the resume's evidence

For each skill, tool and project, record where it appears (role, company, dates) and how strong the evidence is:

- **Proven**: a concrete project with a result, ideally a number ("cut report time from 2 days to 2 hours")
- **Shown**: used in a described project, but no result given
- **Listed**: named in a skills section only

Never invent or stretch experience. If the resume doesn't show a skill, it is a gap, even if the candidate probably has it.

## 5. Match and predict the probes

Rate each requirement **Strong** (Proven, recent), **Partial** (Shown, Listed, or more than 3 years old) or **Gap** (not shown).

Then write the **skeptical read**: the 3 to 5 things a sharp interviewer will press on, for this resume and this role, using the checklist in `references/jd-decoding.md`. Examples: a Critical skill that is only Listed, a claim with no result, a level jump, a domain switch. For a gap between jobs, only suggest preparing a calm one-line explanation; never speculate about the reason.

## 6. Research the company

Run the company-intel skill for this company and role. If the company is unknown or the user wants to skip this, continue with the role alone and say so.

## 7. Build the prep pack and the interview plan

- **Story bank**: 3 to 5 projects from the resume that best prove the Critical requirements. For each: the requirement it proves, then situation, action and result in one line each, using only facts from the resume. Where a number would strengthen it but isn't in the resume, write "[add your number]".
- **Gap plan**: for each Critical gap, an honest bridge: the closest real experience, plus how the candidate would ramp up. Never suggest claiming experience they don't have.
- **Questions to ask the panel**: 3, drawn from the company brief and "the real job", so they show research rather than curiosity.
- **Interview plan**: 6 targets by default, alternating the two interviewers.

| # | Interviewer | Type | Requirement | Anchor | A strong answer must show |
|---|---|---|---|---|---|
| 1 | Technical Lead | Technical | (Critical requirement) | (resume project, gap, or company context) | (2 or 3 specific things) |

Cover every Critical requirement, put at least one target on each item in the skeptical read, and include at least one target where the candidate is strongest.

## 8. Check before presenting

Fix anything that fails:

- Every rating cites a specific line or project in the resume, or says "not shown".
- Every plan target names a requirement and an anchor. A target that would fit any candidate or any company is rewritten.
- Nothing in the analysis is invented: no skills, numbers or company facts that aren't in the inputs or the sources.

## 9. Present the analysis

Lead with a **verdict** in 2 or 3 lines: the real level, how many Critical requirements are Strong, and the single biggest risk. Then:

1. **Role decoded**: real level and "the real job"
2. **Match table**: Requirement · Weight · Evidence from resume · Strength · Match
3. **Market check** (only if it ran)
4. **Skeptical read**
5. **Company brief** (from company-intel, with sources)
6. **Story bank** and **gap plan**
7. **Interview plan**
8. **Questions to ask the panel**

## 10. Hand off

Offer the next step, and follow the matching skill:

- a **question guide** of the likely questions (question-guide skill)
- a **learning plan** for the gaps (learning-plan skill)
- a **mock interview** with this plan (mock-interview skill)

## Data and privacy

- Send only job links, the hiring company's name, role titles and locations to search tools and connectors. Never send any resume content to them, including the names of past employers, clients or projects.
- Turn what the tools return into analysis in your own words. Don't copy postings or other pages into the output; link to them instead.
- Use the resume only within this conversation, and don't repeat contact details such as phone number, email or address. The plugin itself stores nothing.
- Never use personal characteristics (age or date of birth, gender, marital status, family, religion, caste, nationality, disability, health, photos) in ratings, the skeptical read, the story bank or the plan. Judge the fit on skills and evidence only.

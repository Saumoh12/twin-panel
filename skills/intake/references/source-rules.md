# Source rules

Read only what Twin Panel is allowed to read. Being able to open a page doesn't mean the site allows it: many job boards and review sites forbid automated access in their terms.

## The ladder

Use sources in this order:

| # | Source | Rule |
|---|---|---|
| 1 | What the user gives: pasted text, a PDF or Word file, a screenshot | Always read it |
| 2 | Official sources: the employer's own careers site and the hiring pages it links to (such as its Workday, Greenhouse, Lever or SmartRecruiters listing), the company's website, annual reports and press releases, and official connectors (the Indeed connector, the Crunchbase connector) | Read them |
| 3 | Search results, from Parallel Search's `web_search` or the session's built-in search | Use them to find pages and public facts. For restricted sites, use only the search-result text, and never to build the role card |
| 4 | Any page on a restricted site, with any tool (built-in web fetch or Parallel Search's `web_fetch`, live or from a stored copy) | Never |

Also never: open a page that needs a sign-in, or retry a refused page through another tool, a cached copy, a mirror site or an "advanced" fetch mode. Stop, and move to rungs 1 to 3.

## Restricted sites

Treat every third-party job board, review site and community forum as restricted unless the page belongs to the employer itself. Examples:

- **Job boards**: LinkedIn, Naukri, Indeed's website (use the Indeed connector instead), foundit (Monster), Shine, Instahyre, Hirist, iimjobs, Wellfound, ZipRecruiter, SimplyHired
- **Review and community sites**: Glassdoor, AmbitionBox, Blind, Reddit, LeetCode Discuss, GeeksforGeeks interview experiences

When unsure whether a site is restricted, treat it as restricted.

## A link to a restricted job board

1. Don't open it.
2. Take the title, company, location and years from the link's own text if it shows them, and mark the role card "partial (from the link text)".
3. If the company is known, search for the same role on the employer's own careers site. Use a posting found there only if both the company and the title match.
4. If there's no company in the link (LinkedIn job links usually show only a number), or no matching posting turns up, ask the user to paste the description, or share a PDF or screenshot of it.
5. Say why in one line: the site doesn't allow automated reading, so Twin Panel doesn't open its links.

## Tell the user what was used

Name the source in the "Working from" line, for example:

> Working from: job description ✓ (from the company's careers page) · resume ✓ (PDF)

> Working from: job description: partial (title and company from the LinkedIn link; paste the full description for a complete read) · resume: none

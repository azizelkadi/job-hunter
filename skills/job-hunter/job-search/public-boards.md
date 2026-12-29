# Public job boards

For public discovery, prefer the board linked from the employer's site. Where the environment allows published read-only feeds, use the employer's documented board identifier. Use the actual employer domain and region. Do not infer a site identifier from a candidate's private URL or use protected recruiting APIs.

| Board | Optional public GET pattern | Useful evidence |
| --- | --- | --- |
| [Greenhouse](https://docs.greenhouse.io/job-board.html) | `https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs?content=true` | Posting ID, title, location, absolute URL and description |
| [Lever](https://github.com/lever/postings-api) | `https://api.lever.co/v0/postings/{site}?mode=json` or the documented EU host `api.eu.lever.co` | Posting ID, hosted page, application URL, teams and locations |
| [Ashby](https://developers.ashbyhq.com/docs/public-job-posting-api) | `https://api.ashbyhq.com/posting-api/job-board/{board_name}?includeCompensation=true` | Job URL, application URL, work model and available compensation |

Check the current provider documentation if the response differs or access requires credentials. Follow pagination where available. Do not promote unlisted or internal-only records. A missing field is unknown. An updated timestamp may reflect an edit rather than a new posting.

Open the specific application page and run the [open-status check](open-status.md). A feed is a discovery source, not evidence that the candidate applied. Never use submission endpoints during discovery.

Without direct feed access, use the public careers interface or a focused web query such as `site:jobs.ashbyhq.com "role" "country"`. Search snippets alone belong in the verification queue.

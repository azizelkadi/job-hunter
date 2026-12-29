# Job Hunter

A Markdown-only job search assistant. Start with two jobs you would actually consider, build a private record of what you can demonstrate, and use it to find, compare and apply for roles.

**Speak your language. Apply in the employer’s language.** You can discuss your career in Spanish, prepare a CV in English and practise a French interview. The assistant keeps those choices separate.

## Start in ChatGPT

Copy this into a private chat. You can write it in your own language.

> Read https://raw.githubusercontent.com/azizelkadi/job-hunter/main/skills/job-hunter/SKILL.md and use Job Hunter. Reply in the language I use, regardless of the language of this message or my CV. Establish my goals, use two sample vacancies to interview me one question at a time, and build my private profile. Check the submission language for each job. If you cannot read the file, ask me to attach it.

If the link fails, open [SKILL.md](skills/job-hunter/SKILL.md), select **Raw**, then copy the text or download and attach the file. The entire workflow fits in that one file. Reading a GitHub URL does not install anything or automatically load linked files.

For ongoing use, create a private ChatGPT project, add SKILL.md and set the project instruction to “Use the attached Job Hunter guide for my job search. Resume from my latest private profile.” Keep a separate project for each person. A free account can use the text wherever ordinary chat is available. File, browsing and connector limits depend on the account.

## Install where skills are supported

The installable directory is [skills/job-hunter](skills/job-hunter). If your environment supports GitHub skill installation, try this request.

> Review and install the skill at https://github.com/azizelkadi/job-hunter/tree/main/skills/job-hunter and start my private intake in my preferred language.

For manual installation, download the repository and copy the complete `skills/job-hunter` folder into your environment’s supported skills directory. In Codex, a user-level location is `$HOME/.agents/skills/job-hunter/`. Reopen the session if necessary. No packages, API keys or scripts are required. A paid plan alone does not guarantee installation support. Refresh a local copy when you want updates.

## What to ask for

| Goal | Example request |
| --- | --- |
| Start without a CV | Interview me and help me choose two reference jobs. |
| Change careers | Compare my transferable skills with two roles in a new industry. |
| Find openings | Search beyond familiar employers. Include dated sources, eligibility and pay. |
| Decide | Rank unsent roles by fit and compensation. Show the effect of my remote preference. |
| Apply | Tailor my CV and cover letter. Explain the edits in my language. |
| Track | Reconcile my tracker with these receipts and show ambiguous matches. |
| Prepare | Simulate the interview in the employer’s language and coach me in mine. |

## Contents

- [Core workflow](skills/job-hunter/SKILL.md) — the single source of instructions.
- [Private profile template](skills/job-hunter/references/profile.md)
- [Two-job interview examples](skills/job-hunter/references/interview.md)
- [Worked salary and ranking example](skills/job-hunter/references/ranking.md)
- [Tracker and application templates](skills/job-hunter/references/applications.md)
- [Acceptance checks](TESTS.md)

## Share safely

Share the repository URL or the blank guide. Keep CVs, answers, pay expectations, messages and trackers out of public issues, forks and pull requests. Everyone uses their own private files and service connections. This repository has no backend and grants no account access.

For improvements, update the relevant rule in SKILL.md and add a fictional test. Keep repository text in English and candidate interactions multilingual.

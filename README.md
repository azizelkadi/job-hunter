# Job Hunter

A Markdown-only job search assistant. Use **Career Discovery** to explore two jobs you would actually consider, build a private record of what you can demonstrate, and use it to find, compare and apply for roles.

**Speak your language. Apply in the employer’s language.** You can discuss your career in Spanish, prepare a CV in English and practise a French interview. The assistant keeps those choices separate.

## Start in ChatGPT

Copy this into a private chat. You can write it in your own language.

> Read https://raw.githubusercontent.com/azizelkadi/job-hunter/main/skills/job-hunter/SKILL.md and use Job Hunter. Reply in the language I use, regardless of the language of this message or my CV. Establish my goals, run Career Discovery with two sample vacancies and one question at a time, and build my private profile. Check the submission language for each job. If you cannot read the file, ask me to attach it.

If the link fails, open [SKILL.md](skills/job-hunter/SKILL.md), select **Raw**, then copy the text or download and attach the file. The entire workflow fits in that one file. Reading a GitHub URL does not install anything or automatically load linked files.

For ongoing use, create a private ChatGPT project, add SKILL.md and set the project instruction to “Use the attached Job Hunter guide for my job search. Resume from my latest private profile.” Keep a separate project for each person. A free account can use the text wherever ordinary chat is available. File, browsing and connector limits depend on the account.

## Install where skills are supported

The [skills index](skills/README.md) lists one assistant. The installable directory is [skills/job-hunter](skills/job-hunter). If your environment supports GitHub skill installation, try this request.

> Review and install the skill at https://github.com/azizelkadi/job-hunter/tree/main/skills/job-hunter and start my Career Discovery session in my preferred language.

For manual installation, download the repository and copy the complete `skills/job-hunter` folder into your environment’s supported skills directory. In Codex, a user-level location is `$HOME/.agents/skills/job-hunter/`. Reopen the session if necessary. No packages, API keys or scripts are required. A paid plan alone does not guarantee installation support. Refresh a local copy when you want updates.

## What to ask for

| Goal | Example request |
| --- | --- |
| Start without a CV | Start Career Discovery and help me choose two reference jobs. |
| Change careers | Compare my transferable skills with two roles in a new industry. |
| Find openings | Search beyond familiar employers. Include dated sources, eligibility and pay. |
| Decide | Rank unsent roles by fit and compensation. Show the effect of my remote preference. |
| Apply | Tailor my CV and cover letter. Explain the edits in my language. |
| Track | Reconcile my tracker with these receipts and show ambiguous matches. |
| Prepare | Simulate the interview in the employer’s language and coach me in mine. |

## Workspace guide

[SKILL.md](skills/job-hunter/SKILL.md) contains the complete baseline. Each folder starts with a short index and expands one part of the workflow.

| Module | Purpose |
| --- | --- |
| [Career Discovery](skills/job-hunter/career-discovery/README.md) | Turn two target jobs into evidence, preferences and a private career profile. |
| [Ops](skills/job-hunter/ops/README.md) | Run a private Markdown workspace, update records and recover context safely. |
| [Job Search](skills/job-hunter/job-search/README.md) | Find jobs across portals and verify that applications are open. |
| [Compensation](skills/job-hunter/compensation/README.md) | Research pay, assess confidence and compare packages. |
| [Ranking](skills/job-hunter/ranking/README.md) | Compare fit, real pay and personal trade-offs. |
| [Application Tracking](skills/job-hunter/tracking/README.md) | Maintain one private record per role with a verifiable history. |
| [Applications](skills/job-hunter/applications/README.md) | Build evidence-backed documents in the language of each submission. |
| [Interview Prep](skills/job-hunter/interview-prep/README.md) | Practise employer conversations and turn feedback into next steps. |

### A typical session

1. Choose two real jobs. Identify the first unanswered question that could change the candidate’s decision.
2. Write the confirmed evidence to a **private** profile. Keep the public repository free of personal records.
3. Search across channels. Only recommend roles verified open during the current search. Keep uncertain leads separate.
4. Compare actual pay and fit, prepare the chosen application and record its status only when supported by evidence.
5. Resume from the private index on the next visit.

For a concrete walkthrough, see [a fictional session](skills/job-hunter/ops/07-example.md). For maintenance, see [acceptance checks](TESTS.md).

## Share safely

Share the repository URL or the blank guide. Keep CVs, answers, pay expectations, messages and trackers out of public issues, forks and pull requests. Everyone uses their own private files and service connections. This repository has no backend and grants no account access.

For improvements, edit the relevant guide, reflect core behavior in SKILL.md and add a fictional test. Keep repository text in English and candidate interactions multilingual.

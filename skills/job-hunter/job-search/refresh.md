# Recurring searches

Only schedule work when the user requests it and a scheduling tool is available. Record frequency, timezone, queries, destinations, permissions, exclusions and what counts as a meaningful change. Never imply a background job exists without verification.

- **New openings** — search since the previous successful run with a small overlap, deduplicate and report new or materially changed roles.
- **Inbox review** — when authorized, reconcile new application events. Do not send follow-ups automatically.
- **Weekly review** — surface top pending roles, closing dates, active processes and stale vacancies.
- **Monthly review** — examine outcomes by role family, source and resume version. Compare like periods with enough time for responses.

If a connector fails, keep the last successful timestamp, label partial coverage and retry the missing period on the next authorized run. Without scheduling, return a copyable prompt containing the filters and last check date.

# Search records

Keep the search trail distinct from recommendations. A closed or inaccessible ad may explain why a result did not make the shortlist. Record the minimum useful evidence and avoid copying entire third-party descriptions.

## employers.md

One row per employer with normalized name, aliases, business, official careers URL, portal, location coverage, dated evidence of growth or risk, exclusion scope and next check. Keep an intermediary separate from its client.

## runs/YYYY-MM-DD-01.md

Record the task, filters, source coverage, query variants, languages, pages checked, last successful cursor or date, new IDs, refreshed IDs, excluded reasons, verification failures and uncovered areas. A failed portal has incomplete coverage, never “zero jobs”. Increment the run suffix for another search that day.

## jobs/J0001.md

```md
# J0001 — Employer / role
- Original title, level, team and employer requisition
- Primary URL, alternate URLs, source IDs
- Found on, published on, deadline and timezone
- Last checked, availability, direct observation and application route
- Country eligibility, city, arrangement, office frequency, trips
- Contract, work authorization, original language and submission languages
- Main outcomes and explicit must-haves versus preferences
- Experience alternatives and exclusions
- Published base, estimated pay, variable, currency, period and confidence
- Dated sources and conflicting figures
- Role continuity, development, control of location and hours, typical workload and time off, with dated evidence or unknowns
- Matching evidence IDs, gaps and next question
- Related applications, possible duplicates and disposition
```

Use [vacancy checks](../job-search/open-status.md) before publishing a shortlist. Update the same record on rechecks. Preserve the prior observation date and any change.

## shortlist.md

This is a dated view. Record candidate criteria version, filters, confirmed weights and scope, scoring evidence per criterion, coverage, provisional bounds, adjustments counted once, exclusions, ranked IDs, reasons, unresolved pay and sensitivity to assumptions. Regenerate after changes. Never change application states because a rank changed.

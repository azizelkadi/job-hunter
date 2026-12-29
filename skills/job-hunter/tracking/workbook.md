# Workbook design

Use the candidate’s existing file and column names where possible. For a new workbook use a summary and one filterable table across all work arrangements. Add an event log when repeated status updates need history.

| Column group | Fields |
| --- | --- |
| Daily view | Employer, role, status, next step, review date, job link, latest evidence link |
| Location | Country, city, remote eligibility, arrangement, office days, required visits, time zone |
| Fit | Experience, prerequisites, evidence, gap, fit, score and ranking rationale |
| Ranking | Stability, career growth, flexibility, work-life balance, evidence, criteria version, combined score or provisional bounds, weight coverage |
| Pay | Currency, contract type, period, published low/high, estimated low/high, actual fixed offer, variable, equity, pay source, confidence and comparison value |
| Evidence | Source type, application date, latest event, receipt, portal state and last verification |
| Context | Sector, company description, role summary, language, deadline, recruiter and private notes |
| Identity | Stable ID, source job ID, employer requisition, alternate links, CV and letter versions, exclusion reason |

Freeze headers and employer/title. Use dropdowns, real dates, live hyperlinks and numeric money columns. Leave missing numbers blank. Grey the entire row when the localized status is “Not submitted”. Use conditional formatting that clears automatically when the state changes. Keep text labels visible without color. Do not assign follow-up dates to untouched vacancies.

Calculate counts from status and IDs. Track evidence sources separately from process stages. Show total roles, pending, applied including later stages, active, rejected, remote and upcoming actions. Exclude blank rows. Use a copyable table or CSV when spreadsheet creation is unavailable.

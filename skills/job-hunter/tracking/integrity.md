# Duplicates and safe edits

1. Read the newest version. Record its revision, row IDs, hyperlinks, formulas, filters and manual edits. Identify rows by stable ID after sorting.
2. Match an exact source ID or employer requisition. Then compare canonical URL. Only remove known tracking parameters. Preserve identifiers in query strings.
3. For possible duplicates compare employer, team, normalized title, location, level, requirements, compensation and text. Similar roles in different departments, or Senior versus Staff, stay separate.
4. If two ads have identical descriptions and different minima, preserve both links and source-specific floors. If they may represent different openings, flag them instead of merging blindly.
5. Apply only requested changes. Excluding a company from recommendations preserves history. If the person explicitly asks to remove it from both the shortlist and tracker, remove just those records and rebuild dependent counts and links.
6. Recheck the upstream revision before saving. If changed, reload and replay the intended edits. Update the same file when supported. Preserve format and avoid duplicate copies.
7. Reopen or read back. Verify remaining IDs, row count arithmetic, sample links, totals, formulas and changes to status colors. Do not claim a save based on generation alone.

Keep a short private audit entry with what changed, why, evidence and unresolved conflicts. A deleted role should not reappear in the next search unless the user changes that preference.

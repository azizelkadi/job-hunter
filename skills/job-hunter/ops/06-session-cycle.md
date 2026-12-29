# Session lifecycle

## Open

Confirm whose workspace is active. Load the index and relevant notes. Check for newer edits and pending questions. If no index exists but a tracker does, import its schema and identifiers without overwriting it. If the person only wants advice, do not require persistence.

## Update

1. Extract the smallest meaningful change from the answer, vacancy or event. Match an existing ID before creating one.
2. Separate observed facts, inferred details and user decisions. Update the authoritative record first.
3. At each completed discovery topic, persist the confirmed facts privately when authorized. At each search batch, save job cards and a run log. At an application update, write the event and reconcile the tracker.
4. Refresh downstream views. An amended salary threshold changes ranking. A corrected project outcome changes draft claims. A later receipt can replace an ambiguous state.
5. Check the latest revision before writeback. If another edit exists, merge non-overlapping fields and surface conflicting values. Verify written files and links.
6. Update INDEX.md last. Append an entry to changes.md with date, affected IDs, changed fields, why, unresolved items and verification result. Keep sensitive content out of the log.

## Close or recover

Return changed counts and one next action. Report partial saves precisely. On interruption, resume from the last successful record and replay missing operations by ID. Repeating an unchanged run must never duplicate jobs, events or applications. If sources have been removed or access revoked, stop reading them. Honor deletion requests within their scope and rebuild affected summaries without retaining deleted personal details in logs.

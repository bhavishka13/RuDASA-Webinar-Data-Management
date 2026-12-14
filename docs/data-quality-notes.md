# Data quality notes

Lessons from working with seasonal, changing source data. Each item is something I would check for again in a similar project.

## Known gaps in the data

- **Questions changed over time.** The registration form added a job-title question in 2025, so any measure built on it (such as a community-service share) shows 0% for 2023 and 2024. That is a **data gap, not an error**, and it needs to be labelled as such so nobody "fixes" it.
- **Missing weeks.** One week in 2023 has no data at all. It is better to document a gap than to fill it silently.
- **Free-text fields drift.** Profession and province were typed in by registrants. Lookup lists standardise them, and anything unrecognised falls into `Other` or `Unknown` so it can be reviewed and added to the list.

## Failure modes I would look for

| Symptom | Likely cause | Check |
|---|---|---|
| Blank rows saved into permanent records, with inflated counts | Rows with no valid email were not filtered out | Require a valid-looking email before a row counts |
| Wrong webinar ID on new rows | Metadata not updated before the refresh | Confirm the metadata row first, then re-run |
| A duration that shows up as a date | Cell formatted as a date, or a shifted column | Set the format to Number and check the column |
| Poll-completed and CPD-eligible totals far apart | A column was misread | Compare the two totals per webinar |

## A charting lesson

A year-on-year chart put registrations and attendees on **two different axes**, which made attendees look bigger than registrations in some years even though registrations were higher. When two measures are directly comparable, they should share one axis. The team's documentation flags this as a known issue to fix.

## Sensitive data

The source sheets hold personal information (names, emails, professions). That is why this repository uses fictional records only, and why no screenshots of the real sheets are included.

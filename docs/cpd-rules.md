# CPD allocation rules

CPD (Continuing Professional Development) points were the part of the pipeline I worked on most closely. This page documents the rules the team's system applied, based on the team's handover documentation, and shows how they can be checked on fictional data.

## The rules

| Person | Condition | Points |
|---|---|---|
| Attendee | At least 45 minutes attended **and** poll completed | 1 |
| Host | Always | 1 |
| Presenter | Presenter flag set by a person | 2 |

The presenter flag is the **only manual input** in the CPD logic. Everything else is derived from the cleaned attendance and poll data.

## Where the logic sat in the pipeline

CPD logic lived in the **Master** layer: an eligibility column worked out whether each attendee met the duration and poll criteria, and a separate CPD sheet turned eligibility (plus the host and presenter rules) into a points value. Cleaned results were then copied into an append-only **Permanent** store when a webinar was saved. See [`system-architecture.md`](system-architecture.md).

## Why the presenter flag is manual

The presenter's name appears in the webinar topic, not in a separate field, so it could not be matched to an attendee record reliably by formula. A person ticks the flag during review, **before** the webinar is saved. Because the flag is copied at save time, a missed flag has to be corrected by hand in the permanent records and noted in a change log.

## A sense check I would always run

For a single webinar, the number of people who **completed the poll** and the number who were **CPD eligible** should be close. A large gap usually means a column was misread (for example, a duration read from the wrong field).

In Sheets, compare `COUNTIF` of completed polls with `SUM` of the points column for each webinar.

## Check it on fictional data

Import [`data/synthetic_webinar_records.csv`](../data/synthetic_webinar_records.csv) into Google Sheets and apply the formulas in [`examples/spreadsheet-formula-examples.md`](../examples/spreadsheet-formula-examples.md). The `expected_cpd_points` column is the answer key.

The sample data includes deliberate edge cases:

- exactly 45 minutes (eligible) and 44 minutes (not eligible);
- a long attendance with a **blank** poll response (not eligible);
- inconsistent text such as `" nurse "`, `yes`, `YES ` and `MEDICAL OFFICER`;
- a host and a presenter row.

## Assumptions and limits

- In the formula example, presenter is checked before host. The documentation does not say what happens when one person is both, so this is an assumption for illustration only.
- Blank or unexpected poll values are treated as "not completed".
- The examples are for teaching purposes. They are not the original workbook or script.

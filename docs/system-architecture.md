# System architecture

The team's system turned three Zoom exports per webinar into a cleaned, permanent record and a live dashboard, using only Google Sheets, Apps Script and Looker Studio. This page summarises that design at a conceptual level. It was a **team build**; the sections below say where my own contribution sat.

![Five-layer pipeline diagram](workflow.png)

## The five layers

| Layer | Purpose | Edited by |
|---|---|---|
| 1. Raw | Zoom registration, participant and poll exports, pasted unchanged | A person (paste only) |
| 2. Clean | Standardised versions of the raw data | Script only |
| 3. Master | Joins and formulas, including CPD eligibility and points | Formulas only |
| 4. Permanent | Append-only history of every webinar | Script only |
| 5. Config and logs | A column map and an audit log | Column map by a person; log by script |

A separate membership layer matched attendees to a member list. I did not work on it.

## What I contributed

- **Layer 2 (Clean):** cleaning poll and CPD spreadsheet data with formulas.
- **Layer 3 (Master):** working with a teammate on the CPD allocation process.
- **Layer 4 (Permanent):** collaborating with a teammate on Apps Script that stored cleaned data as a historical record.
- **Historical data:** helping add attendance and CPD records for 2023, 2024 and 2026.

I did not build the dashboard, and I do not claim sole authorship of the Apps Script.

## Design decisions worth noting

These are the decisions I find most interesting from a data-management point of view.

**Raw data is never edited.** Staff paste exports exactly as downloaded. All cleaning happens in later layers, so a mistake can always be traced back to the original export.

**A column map instead of hard-coded columns.** Zoom changed its export layout between years. Rather than rewriting code for each layout, a configuration sheet maps each standard field (such as Email or Profession) to the exact header text in that year's export. Columns are found by header name, not position, so a new layout needs a new map entry and no code change.

**An append-only permanent store with duplicate protection.** Each saved row carries a key built from the webinar ID and the lower-case email address. A row that is already stored is never added twice, and saving a webinar that already exists triggers a warning.

**An audit log.** Every save writes a timestamped row recording what was saved and how many rows, so a person can confirm a save worked without reading code.

**Guard rails for non-technical users.** The handover documentation limits staff to pasting data and using a custom menu, and states plain rules: never type into Clean, Master or Permanent sheets, never reorder columns, never rename a sheet.

## What a webinar run looks like

1. Export the three Zoom reports as CSV.
2. Clear the Raw sheets and paste the new data (including the header block that holds topic, start time and duration).
3. Run the menu's refresh to produce the Clean sheets.
4. Check metadata, row counts and blank rows.
5. Set the presenter flag.
6. Save to history, then confirm in the audit log.

About 15 minutes per webinar, by the team's estimate.

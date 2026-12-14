# RuDASA Webinar Data Management

A documentation-led portfolio case study based on my 2026 University of Pretoria JCP community project with the Rural Doctors Association of South Africa (RuDASA).

**In short:** a five-person team built a semi-automated Google Sheets and Apps Script pipeline that turns Zoom webinar exports into a clean, permanent record, including CPD (Continuing Professional Development) points. My part focused on cleaning poll and CPD data and on the CPD allocation process.

![Five-layer pipeline diagram](docs/workflow.png)

## Project at a glance

| | |
|---|---|
| **Client** | Rural Doctors Association of South Africa (RuDASA) |
| **Context** | University of Pretoria JCP community project, 2026 |
| **Team** | Five students |
| **Scale** | 32 webinars, 2023 to 2026 |
| **Stack** | Google Sheets, Google Apps Script, Looker Studio (team dashboard) |
| **My hours** | 48 community-service hours |

## Project context
The team worked on consolidating webinar registration, attendance and poll information. Registration questions had changed over time, so the records needed to be reviewed and standardised. The system was handed over to RuDASA together with a user manual so staff can run it without the original team.

## My contribution
My individual responsibilities included:
- identifying data-input points and considering how registration data could be standardised as questions changed;
- cleaning poll and CPD spreadsheet data using spreadsheet formulas;
- working with a teammate on the process for allocating CPD points based on attendance duration and poll completion;
- collaborating with a teammate on Apps Script to store cleaned data and maintain historical records;
- helping add historical attendance and CPD-point data for 2023, 2024 and 2026.

## The CPD rules in one table

| Person | Condition | Points |
|---|---|---|
| Attendee | At least 45 minutes **and** poll completed | 1 |
| Host | Always | 1 |
| Presenter | Presenter flag set by a person | 2 |

Details and edge cases are in [`docs/cpd-rules.md`](docs/cpd-rules.md).

## What is in this repository?

```
.
├── README.md
├── docs/
│   ├── project-overview.md       context, my role and scope
│   ├── system-architecture.md    the five-layer design and key decisions
│   ├── cpd-rules.md              CPD allocation rules and sense checks
│   ├── data-workflow.md          the step-by-step flow for one webinar
│   ├── data-quality-notes.md     data gaps, failure modes and lessons
│   └── workflow.png              pipeline diagram
├── examples/
│   └── spreadsheet-formula-examples.md   illustrative formula patterns
└── data/
    └── synthetic_webinar_records.csv     fictional records with an answer key
```

## Try it in Google Sheets
Import `data/synthetic_webinar_records.csv` into a new Google Sheet, then apply the formulas from `examples/spreadsheet-formula-examples.md`. The `expected_cpd_points` column is the answer key, so you can check your formulas against it.

## Important scope note
This is a portfolio case study, not the original RuDASA workbook or production system. I no longer have access to the original Google Sheets or Apps Script project. The sample data is entirely fictional, and the formulas are illustrative re-implementations rather than copies of the original code. System-level descriptions are based on the team's handover documentation. I have not included dashboard work as an individual contribution or claimed sole authorship of the Apps Script.

## Tools and skills
**Tools:** Google Sheets, spreadsheet formulas, Google Apps Script (collaborative contribution).

**Skills:** data cleaning, data standardisation, spreadsheet-based data management, CPD eligibility processing, historical record management, data-quality checking, documentation and teamwork.

## Privacy
No real attendee, member or other personal information is included. Do not upload confidential source spreadsheets, restricted screenshots or code you do not have permission to share.

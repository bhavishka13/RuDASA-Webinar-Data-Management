# Data workflow

A high-level explanation of the webinar-record workflow, based on the team's handover documentation. It is not a technical reconstruction of the original workbook or script. For the layered design behind it, see [`system-architecture.md`](system-architecture.md).

1. **Collect source records:** registration, participant and poll exports for one webinar.
2. **Paste raw data unchanged:** the originals are kept exactly as downloaded.
3. **Review and standardise fields:** identify changing registration questions and align values (for example, profession and province) so records can be compared across years.
4. **Clean spreadsheet data:** produce clean registration, participant and poll tables, with blank rows removed.
5. **Apply CPD allocation criteria:** at least 45 minutes **and** a completed poll earns an attendee 1 point. The host always earns 1 and a flagged presenter earns 2. See [`cpd-rules.md`](cpd-rules.md).
6. **Check:** confirm the webinar's metadata, row counts and totals before saving.
7. **Maintain historical records:** append the cleaned webinar to an append-only store, skipping duplicates, and log the save.

![Workflow diagram](workflow.png)

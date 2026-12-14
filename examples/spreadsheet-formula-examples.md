# Illustrative spreadsheet formula examples

These are generic examples of spreadsheet techniques relevant to the type of cleaning described in my project. They are **not the original RuDASA formulas**.

Assume one row per attendee, with:
- `A2`: a profession value that may have inconsistent capitalisation or extra spaces.
- `B2`: attendance duration in minutes.
- `C2`: a poll response such as `Yes` or `No` (possibly blank).
- `D2`: `TRUE` if this person is the host.
- `E2`: `TRUE` if the presenter flag has been set.

## Standardise text
```excel
=PROPER(TRIM(A2))
```
Removes leading and trailing spaces and standardises capitalisation. In a real workflow, category mapping is also needed (for example, aligning abbreviations and full profession names).

## Map free text to a standard category with a lookup list
```excel
=IFERROR(VLOOKUP(LOWER(TRIM(A2)), Profession_Lookup!A:B, 2, FALSE), "Other")
```
Anything not in the lookup list becomes `Other`, so unknown values are visible and can be added to the list later.

## Standardise a yes/no poll response
```excel
=LOWER(TRIM(C2))="yes"
```
Returns `TRUE` for `Yes`, `yes` and `YES `, and `FALSE` for `No`, blanks and anything unexpected.

## Check the attendance threshold
```excel
=B2>=45
```

## Combine the two criteria for attendee eligibility
```excel
=AND(B2>=45, LOWER(TRIM(C2))="yes")
```
An attendee needs the minimum duration **and** a completed poll.

## Allocate points: attendee, host and presenter
```excel
=IF(E2=TRUE, 2, IF(D2=TRUE, 1, IF(AND(B2>=45, LOWER(TRIM(C2))="yes"), 1, 0)))
```
Presenter earns 2, host earns 1, and everyone else earns 1 only if both attendee criteria are met. The order of the checks is an assumption for this example.

## Apply it to a whole column at once
```excel
=ARRAYFORMULA(IF(ROW(B2:B)=1, "CPD_Points",
  IF(B2:B="", "",
    IF(E2:E=TRUE, 2,
      IF(D2:D=TRUE, 1,
        IF((B2:B>=45)*(LOWER(TRIM(C2:C))="yes"), 1, 0))))))
```
One formula in the header row fills the whole column, so new rows are calculated automatically. Note that `TRIM` and `LOWER` inside `ARRAYFORMULA` work on whole ranges.

## Build a duplicate-protection key
```excel
=C2 & "|" & LOWER(TRIM(B2))
```
Here `C2` is a webinar ID and `B2` is an email address. A key made of the two lets a script or a `COUNTIF` check spot a row that has already been saved.

## Reminder
These formulas are portfolio teaching examples only. They should not be described as the formulas used in the original RuDASA workbook. You can test them against the answer key in [`data/synthetic_webinar_records.csv`](../data/synthetic_webinar_records.csv).

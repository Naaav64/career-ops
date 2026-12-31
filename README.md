# career-ops

A personal automation assistant that tracks a 26-week career transition plan
(Jan–Jul 2027) and keeps two Google Sheets workbooks up to date.

It runs from a home server, posts a daily brief to Discord, and maintains an
itinerary workbook and a job-search CRM workbook.

## Why this repo exists

This repository exists to publish the project's **privacy policy** and **public
homepage** so that the Google OAuth consent screen can be completed for the
`career-ops` application.

## What the app does

| Area | Behaviour |
|---|---|
| Reads | Two Google Sheets workbooks: a day-by-day itinerary, and a job-search / NJ unemployment work-search log |
| Writes | Checkbox completion flags, daily notes, and appended employer-contact rows |
| Stores | OAuth tokens on the local machine only |
| Sends | Daily summaries to a private Discord channel |

## What it does *not* do

- It does not read Gmail or Google Calendar.
- It does not upload spreadsheet contents to any third-party service.
- It does not share data with anyone other than the operator.

## Scope requested

| Scope | Reason |
|---|---|
| `drive.readonly` | Locate the two workbooks by name |
| `spreadsheets` | Read and update cells in those workbooks |

## Links

- [Privacy Policy](./PRIVACY.md)

## Contact

Raise an issue in this repository.

## License

MIT.
# Privacy Policy — career-ops

**Last updated: 2026-12-31**

This policy describes what data `career-ops` accesses, why, how it is stored,
and what you can do about it.

## 1. What this application is

`career-ops` is a single-user, self-hosted personal assistant. It runs on the
operator's own computer. It is not a commercial product, has no other users,
and collects no data about anyone other than the operator who authorized it.

## 2. What data is accessed

When you authorize `career-ops`, you grant it access to:

| Permission | What it reads | Why |
|---|---|---|
| Google Drive (read-only) | File names and metadata of Google Sheets in your Drive | To locate the specific workbooks it manages |
| Google Sheets | Cell contents of two specific spreadsheets | To track a career plan and log work-search activity |

The two spreadsheets are:

1. A day-by-day upskilling and career itinerary workbook
2. A job-search CRM and New Jersey unemployment work-search log

## 3. What the application does with that data

- Reads rows to produce a daily summary for the operator.
- Updates checkbox columns, notes, and appends contact-log rows **at the
  operator's explicit request only**.
- Posts summaries to a Discord channel controlled by the operator.

The application **does not**:

- Access Gmail, Google Calendar, or Google Drive file contents other than the
  two named spreadsheets.
- Sell, rent, or share any data with third parties.
- Transmit spreadsheet contents to any external service other than the local
  Discord channel the operator configures.
- Use collected data for advertising, analytics, or model training.

## 4. Where data is stored

| Data | Location |
|---|---|
| OAuth access and refresh tokens | Encrypted-at-rest local files on the operator's machine (`gdrive-creds/`) |
| Spreadsheet contents | Remain in Google Sheets; cached only transiently during a run |
| Operational summaries | Local logs on the operator's machine |

Nothing is stored on any server controlled by the application author beyond
what Google already stores.

## 5. How long data is kept

- OAuth tokens persist until revoked (see §7) or until the authorization is
  removed from your Google account.
- Local logs are retained indefinitely but contain no personal data beyond what
  you place in the spreadsheets yourself.
- Spreadsheet data is retained by Google under Google's own policies.

## 6. Sharing and disclosure

No data is shared with any third party. There is no third-party analytics,
tracking, or advertising in this application.

The only outbound transmission is the operator's own Discord messages, sent to
a private channel that the operator controls.

## 7. Your rights and how to exercise them

You may, at any time:

- **Revoke access** — visit
  [Google Account → Third-party access](https://myaccount.google.com/permissions)
  and remove `career-ops`. This immediately invalidates stored tokens.
- **Delete data** — delete the spreadsheets, or clear the local `gdrive-creds/`
  directory.
- **Request a copy** — the data is in your own Google account and local disk.

Because the application serves a single operator and stores nothing centrally,
revoking access fully stops all data collection.

## 8. Changes to this policy

Any change will be committed to this repository with an updated "Last updated"
date above.

## 9. Contact

Open an issue in the repository linked below.

---

*This policy reflects a self-hosted, single-user tool. It is written to match
Google's requirements for OAuth consent screen disclosure.*
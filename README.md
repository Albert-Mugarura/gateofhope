# Gate Of Hope — Savings Dashboard

A single-page savings tracker for the Gate Of Hope family SACCO.

**Live site:** https://albert-mugarura.github.io/gateofhope/

The page no longer contains any savings figures. It reads two tables and computes
everything else — arrears, charts, the month-by-month grid, the "as of" date,
months active, and the future projections. You only ever update the two tables.

---

## The two tables

### `Members`

One row per person. Columns (header names are case-insensitive):

| Column | Required | Meaning |
|---|---|---|
| `Name` | yes | Full name. Must match the name used in payments. |
| `Role` | no | Chairperson, Treasurer, Member… (defaults to `Member`) |
| `Photo` | no | Image filename in the repo, e.g. `Albert1.jpeg`. Blank = initials. |
| `Joined` | no | First month they saved, `YYYY-MM`. Defaults to the group start. |
| `Status` | no | `Active` or `Future`. `Future` = not yet saving, excluded from all money figures. |
| `Monthly` | no | Per-person override if someone pays a different amount. Blank = 5,000. |

### `Payments`

One row per payment. **This is the only table you add to each month.**

| Column | Required | Meaning |
|---|---|---|
| `Date` | no | When the money was received (`YYYY-MM-DD`). Informational only. |
| `Member` | yes | Who paid. Must match a `Name` in the Members table. |
| `Month` | yes | Which month the payment is *for*, `YYYY-MM`. This drives the tracker. |
| `Amount` | yes | Amount in UGX, e.g. `5000`. Digits only. |

A payment of less than 5,000 shows as an amber **part payment** instead of green.
Paying 10,000 for one month is allowed; it counts in full toward the total.

If a name is misspelled, or a row has no month or no amount, the page shows a
warning banner listing the bad rows instead of silently dropping them.

---

## Monthly routine (Google Sheet)

Once connected, updating takes about a minute:

1. Open the sheet on your phone.
2. On the **Payments** tab, add one row for each person who paid:
   `2026-12-03 | Kirabo Lucia | 2026-12 | 5000`
3. Done. The site is current the next time anyone opens it.

You do not add anything for people who did not pay — a missing row simply means
"not paid yet", and it turns red on its own.

### Setting up the Google Sheet (one time)

1. Go to <https://sheets.new> and name it **Gate Of Hope Savings**.
2. Rename the first tab to **Members** and the second to **Payments**.
3. In **Members**, put the header row `Name | Role | Photo | Joined | Status | Monthly`
   and paste the contents of `data/members.csv`.
4. In **Payments**, put the header row `Date | Member | Month | Amount`
   and paste the contents of `data/payments.csv`.
5. Publish each tab as CSV:
   - **File → Share → Publish to web**
   - Left dropdown: the tab name (e.g. `Members`)
   - Right dropdown: **Comma-separated values (.csv)**
   - Click **Publish**, copy the link.
   - Repeat for the **Payments** tab.
6. Open `index.html`, find the `CONFIG` block at the top of the `<script>`, and paste:

   ```js
   membersUrl:  "https://docs.google.com/spreadsheets/d/e/.../pub?gid=0&single=true&output=csv",
   paymentsUrl: "https://docs.google.com/spreadsheets/d/e/.../pub?gid=1234&single=true&output=csv",
   ```
7. Commit and push. Reload the site.

### Who can edit?

Only accounts you explicitly share the sheet with. **Publishing to the web is
read-only** — it gives visitors a way to *read* the numbers, never to change
them. Keep the sheet shared with your own Google account only (plus anyone you
want to help), and nobody else can touch the records.

Note that published data is public to anyone who has the link, exactly like the
website itself. If the figures must stay private, this approach is not suitable —
you would need a login-protected backend instead.

---

## Fallback and offline behaviour

If `membersUrl` / `paymentsUrl` are left empty, the page reads the CSV files in
`data/` instead. That is how it works today.

If a live source fails to load, the page falls back to the last copy it saved in
the visitor's browser and shows a yellow *"Showing saved data"* banner, so the
dashboard degrades instead of going blank.

Because the page uses `fetch`, it must be served over `http(s)` — opening
`index.html` directly from disk will not load the CSV files.

---

## Settings in `CONFIG`

```js
groupStart: "2024-12",   // first month of savings
monthly: 5000,           // default contribution per member
asOf: "2026-12",         // null = always use the current calendar month
projectionYears: [2026, 2027, 2028, 2030]
```

Set `asOf` to `null` and the dashboard will always run up to the current month
by itself. While it is a fixed string, that one value is the only thing you need
to change when a new month starts.

---

## About the starting data

The `Payments` rows currently in `data/payments.csv` were reconstructed from the
old site, which only stored a single arrears total per member. They are spread
across each member's earliest months in order, which reproduces exactly what the
old dashboard displayed — but it is an assumption, not a real record.

Now that individual months exist, correct any month that is wrong by editing the
row's `Month` value. From here on, everything entered is genuine history.

---

## Files

```
index.html          the whole site (HTML + CSS + JS)
data/members.csv    who is in the group
data/payments.csv   the payment ledger
*.jpeg              member photos
```

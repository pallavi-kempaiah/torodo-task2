# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar Friday/Saturday slots page showed 17 slots ending at 10 pm - 11 pm instead of 18 slots including 11 pm - midnight. | `src/slots.js` (`openHours`) — only read `venue.closes` (`23:00`) and ignored `venue.lateClose` (`Fri`/`Sat` -> `24:00`) from `data/venues.json`. | Checked `venue.lateClose?.days?.includes(day)` and used `venue.lateClose.closes` when applicable so late-close days include `23:00–24:00`. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |

| 2 | C3 | Thursday 5 pm - 6 pm slot on Cricket box 1 showed off-peak pricing instead of peak pricing. | `src/pricing.js` (`priceFor`) — peak-hour check used `hour > 17` (missing `17:00`), and `new Date(date)` parsed `YYYY-MM-DD` in UTC, shifting day-of-week checks. | Changed peak cutoff to `hour >= 17` and added `localDayOfWeek` to parse `YYYY-MM-DD` in local time. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |

| 3 | C5 | Entering a valid Indian mobile number with a `+91` prefix (e.g., `+91 98xxx xxxxx`) failed with "Please give a valid 10-digit Indian mobile number." | `src/phone.js` (`normalisePhone`) — only stripped spaces (`raw.replace(/ /g, '')`) and did not strip `+91`, `91`, leading `0`, or dashes/parentheses before checking `/^[6-9]\d{9}$/`. | Stripped whitespace, dashes, and parentheses, and removed optional `+91`, 12-digit `91`, or 11-digit leading `0` prefixes before validating 10 digits starting with `6`–`9`. | `node --test` / `test/phone.test.js` (if present) |
## The migration I added

*Not started yet — add the migration file name, what it creates, and why a JS-only check cannot prevent double bookings once you complete that part of Task 2.*

## Replay results

- Self-check day 2026-11-28: *pending — paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.*
- Proof day 2026-12-05: *pending — paste the `fingerprint` line.*

## One thing I learned

*Draft to update once Task 2 is wrapped:* Checking venue-specific rules like `lateClose` in the slot generator rather than hardcoding closing hours keeps weekend availability accurate across venues. Even a small edit in `src/slots.js` can break the app if it throws on missing optional fields, so re-running targeted tests and restarting the server after each change is essential.

Checking venue-specific rules like `lateClose` in `src/slots.js` and avoiding UTC date-parsing shifts in `src/pricing.js` keeps weekend slots and peak pricing accurate. Re-running targeted tests and restarting the server after each edit catches regressions early.
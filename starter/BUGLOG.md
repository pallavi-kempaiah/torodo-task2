# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar Friday/Saturday slots page showed 17 slots ending at 10 pm - 11 pm instead of 18 slots including 11 pm - midnight. | `src/slots.js` (`openHours`) — only read `venue.closes` (`23:00`) and ignored `venue.lateClose` (`Fri`/`Sat` -> `24:00`) from `data/venues.json`. | Checked `venue.lateClose?.days?.includes(day)` and used `venue.lateClose.closes` when applicable so late-close days include `23:00–24:00`. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |

## The migration I added

*Not started yet — add the migration file name, what it creates, and why a JS-only check cannot prevent double bookings once you complete that part of Task 2.*

## Replay results

- Self-check day 2026-11-28: *pending — paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.*
- Proof day 2026-12-05: *pending — paste the `fingerprint` line.*

## One thing I learned

*Draft to update once Task 2 is wrapped:* Checking venue-specific rules like `lateClose` in the slot generator rather than hardcoding closing hours keeps weekend availability accurate across venues. Even a small edit in `src/slots.js` can break the app if it throws on missing optional fields, so re-running targeted tests and restarting the server after each change is essential.
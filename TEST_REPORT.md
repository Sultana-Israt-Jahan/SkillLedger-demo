# SkillLedger v5.0 test report

Tested in headless Chromium (desktop and 390 px phone width). Not tested: real phones, Safari, Firefox, two devices, screen readers, Excel/Word opening exports.

| Area | Result |
|---|---|
| Earlier suites (t1 18 checks, t2, t3, t4, t6–t13) | all pass; t5 (phase-1 demo) retired because the demo now opens on a login page |
| New: demo login for 6 roles + wrong passcode + Show/Hide (t14) | 22 pass |
| New: route guards, trainer isolation, no horizontal scroll on phone, bulk accounts + CSV, passcode not stored in clear, 30 s lockout, persistence (t15) | 34 pass |
| Reports: month, range, year, FY, scorecard | pass |
| Bangla keys missing at runtime across the new pages | none |

Private-version login: could not be reproduced (setup, reload, login, and opening v4 over v1.1 data all worked). Likely causes are a typo in a hidden passcode, the 30-second lock after 5 wrong tries, or a phone/file viewer that does not keep browser data between opens. v5 adds Show/Hide, clearer messages and a Welcome-screen hint.

Known limits: security is browser-side only; files over 500 KB are refused; uploaded Excel/PDF/Word are stored, not read.

## v5.1 additions
- t16 (recovery key shown once, wrong key refused, reset works, new passcode works, countdown ticks and survives reload, Access sections, passcode history, hashes only in storage): 11 pass.
- Excel (.xlsx) import of employees through the Import page: 2 rows read and applied (file made with openpyxl; Excel itself not tested).
- t14 22 pass, t15 34 pass after the header change. t3 has one known false alarm (a person's name passing through the translator).
- Capacity (headless Chromium, synthetic data): 2,000 employees + 1,000 trainings with 20 nominees each = 1.4 MB, pages open in 0.07 to 0.4 s. 5,000 employees + 3,000 trainings = 4.1 MB, People page takes about 3 s and the browser limit of about 5 MB is close. Practical advice: up to about 3,000 employees and 2,000 trainings; beyond that a server database is needed.


## Version 6.0 test summary (Chromium, headless, desktop 1280 px and phone 375 to 390 px)
- Employee profile: form checks (bad email, unknown manager, impossible dates), name matched to existing department spelling, saved record shows joining date and tenure, CSV export. Passed (8 checks).
- Reports: filters change the on-screen rows; CSV download has the same rows plus period and filter lines; department filter keeps each person's exact cost share; start and end date columns; register indicators. Passed (11 checks).
- Impact and Insights: chart rendering, data table toggle, PNG download, outcome explorer, outcome sheet CSV and Excel, impact form validation (text in a number box, applied over 100), Bangla digits accepted, saved values shown on the Training file; Employee, Trainer, Line manager and Head dashboards show their charts and no cost data; no horizontal scroll on phone for Insights. Passed (34 checks).
- Phone sweep of Insights, People, Reports, Register, Training file, Help, both modals and four role pages: no horizontal scrolling, no page errors. Passed.
- Regression of earlier versions (money maths, status, validation, accounts, lockout, recovery key, route guards, imports): passed. One known false alarm: a person's name passing through the translator.
- Bangla scan of all new screens: no missing translations. The Bangla wording is by Claude and should be read by a Bangla speaker.
- Not tested: Excel and Word opening the downloaded files, Safari, Firefox, real phones, two devices.

## Version 6.1 test summary
- Starter passcode and accounts: short starter rejected; accounts created for all employees with ID = Employee ID; no readable passcode stored in accounts; a new employee gets an account; the first sign-in shows a page that cannot be skipped; the starter and a repeat of it are refused; own passcode saved; Settings change works. Passed (16 checks).
- Live roles: adding two direct reports gave the person a Team view listing exactly them; removing them took it away; a person ticked Head of department saw the department. Passed.
- Power BI pack: opens as a workbook with ReadMe, Employees, Trainings, Participation (248 rows in the demo) and KPIs. New joiners table lists all 7 demo joiners. Passed.
- Regression of v6.0 tests (profile, reports, impact, role dashboards, phone widths) passed.
- Not tested: opening the pack in Power BI itself, other browsers, two devices.

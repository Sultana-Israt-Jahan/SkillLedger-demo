# SkillLedger test report (versions 5.0 to 7.9)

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

## Version 7.9 test summary

All earlier suites re-run and pass (t14 to t36). One check in t21 timed out once and passed on the next run (a timing wait, not a failure of the feature). New suite t37, 14 checks, run on the empty private build: employees import (dates in three styles, grade, employment type, email, an impossible date is rejected), trainings import, attendance import adding new nominees and updating existing ones, rejection of unknown IDs and repeated rows, skill import with four kinds of bad rows, and the real file-upload, preview and Apply path in the page. Limits: Chromium only; real phones, Safari and Firefox untested.

## Version 7.8 test summary

All earlier suites re-run and pass (t14 to t34). Older suites that start the private build now tick the test-records box explicitly, because it is no longer ticked by default. New suite t35 (7 checks): the private build starts empty with the box unticked, every page opens on empty data without errors. New suite t36 (19 checks): bins and grade groups add up to active people, quarters add up to attendances, absences never exceed nominations, top-20% share in range, graceful no-previous-year message and the chart when data exists, table toggle, role redirects, no errors on empty data. A separate check confirmed that Erase everything keeps the Owner passcode and removes all records. Limits: Chromium only; real phones, Safari and Firefox untested.

## Version 7.7 test summary

All earlier suites re-run and pass (t14 to t33). New suite t34, 23 checks: trainings and totals match the data, department sums equal active people, reach within 0 to 100, highlights present, year selector, management comments saved and shown, print content, Word and Excel downloads, role redirects, no page errors. Limits: Chromium only; the print dialog was replaced by a stub in the test; real phones, Safari and Firefox untested.

## Version 7.6 test summary

All earlier suites re-run and pass (t14 to t32; t24 now 70 with the twelve-table Power BI pack). New suite t33, 33 checks: seeded certificates with unique numbers and codes, valid SVG, issue without duplicates, PNG and SVG downloads (real PNG header), code check (valid, unknown, revoked), revoke with reason, filter, expiry, signatory, manager scope and read-only, employee card, trainer redirected, no page errors. Limits: Chromium only; real phones, Safari and Firefox untested.

## Version 7.5 test summary

All earlier suites re-run and pass (t14 to t31; t24 now 70 with the eleven-table Power BI pack). New suite t32, 25 checks: seeded checklists, start with date validation and buddy, due dates from the start date, tick and progress, add and remove steps, filter, exports, manager scope, employee ticks own steps only, trainer redirected, no page errors. Limits: Chromium only; real phones, Safari and Firefox untested.

## Version 7.4 test summary

All earlier suites re-run and pass (t14 to t30, t24 now 70 with the ten-table Power BI pack). New suite t31, 28 checks: seeded plans, create, validation (goal required, target not below level), fill from gaps, agree, mark done, edit resets agreement, filters, exports, manager scope (no own plan), employee sees plan and confirms, trainer redirected, no page errors. Limits: Chromium only; real phones, Safari and Firefox untested.

## Version 7.3 test summary (Chromium, headless)

| Area | Result |
|---|---|
| New t30: register page, seed, unregistered list and add, validation (name, duplicate, email), save, detail view, stats match trainings, plan vendor link, CSV, role access (HR sees; head and trainer do not) | 19 pass |
| t29 (plan) 22, t28 (7.1) 39, t26 35, t27 9, t25 12 | pass |
| t24 (exports, Power BI pack 9 tables, Bangla complete) | 70 pass |
| t14 to t21 regression | pass |

Not tested: real phones, Safari, Firefox, two devices.

## Version 7.2 test summary (Chromium, headless)

| Area | Result |
|---|---|
| New t29: plan page, seed items, evidence suggestions without duplicates, add, validate, save, budget, filters, CSV and Excel, head read-only and scoped, manager and employee redirected | 22 pass |
| t28 (7.1 features) | 39 pass |
| t26, t27 (cases) | 35 and 9 pass |
| t24 (exports, Power BI pack now 8 tables, Bangla complete) | 70 pass |
| t25 | 12 pass |
| t14 to t21 regression | pass |

Not tested: real phones, Safari, Firefox, two devices.

## Version 7.1 test summary (Chromium, headless)

| Area | Result |
|---|---|
| New t28: Home Today panel, Reach by department, named untrained list, Problems view, 5-Whys questions follow causes, custom question, AI prompt text, signature stored and shown, paper comment with inline scan, report with signature, scan, 5 Whys and small integrity line, signature required, question bank edit, no page errors | 39 pass |
| t26 (cases, demo) with signature drawing | 35 pass |
| t27 (cases, private build, real passcodes) | 9 pass |
| t24 (exports, Bangla complete on new pages) | 70 pass |
| t25 | 12 pass |
| t14 to t22 regression | pass (t19 label updated for the renamed chart) |
| Layout at 390, 820 and 1366 px: no horizontal scroll, charts readable | pass |

Not tested: real phones, Safari, Firefox, touch drawing on a real screen, two devices.

## Version 7.0 test summary (Chromium, headless)
- New suite t26, 35 checks (demo build): nine seeded cases open and their signature chains verify; wrong passcode refused; owner signs, execution recorded, follow-ups scheduled, closing report written and signed through to a closed case with a stored approved copy; on-behalf signing flagged; a changed field after signing is detected; approved copy downloads; new case from an example, submitted, returned; CSV register downloads.
- Visibility: HR and Owner see all; head sees only own department; line manager sees own team and own people, no department cases, cannot sign another role's step; employee and trainer have no Cases page and an empty list.
- t27, 9 checks (private build): empty state, case created by typing, wrong passcode refused, own passcode accepted, PDF attached and an .exe refused, data survives a reload.
- t24 (70) and t25 (12) updated and passing (Power BI pack now eight sheets); Bangla: no missing translations on the new pages. Regression t14 to t22 pass.
- Not tested: opening the downloaded report in Word, approvals by two people on two devices, Safari, Firefox, real phones. The signature check is inside one browser, so it is not tamper-proof against someone with access to that browser's storage.

## Version 6.2 test summary (Chromium, headless)
- New suite t24, 70 checks: month and day arithmetic (month-end clamp, leap day), status rules (expires today is Due soon, expired yesterday, one-off never expires, new joiner inside and past the grace days), training-based completion (present counts, absent does not, failed assessment does not, passed does), every applicable person listed, filters narrow rows, CSV rows equal filtered rows and carry the filter lines, Excel downloads, rule and profile forms (empty name, duplicate name, duplicate profile refused), recorded completion makes a person compliant, future date refused, gap equals required minus rated, a surplus gives no gap, unrated gives no gap, most specific profile wins, rating saved and cleared, Power BI pack has seven sheets including Compliance and SkillGap.
- Roles: head sees only own department and rates only in scope; line manager rates people in scope, not others and not self; employee sees own cards, no nav entry, is redirected from both pages and cannot rate; trainer is redirected; HR sees all and can record.
- Phone width: no horizontal scrolling on Compliance, Skills, Insights, Home, My learning, Team. Bangla: no missing translations on the new pages.
- t25, 12 checks in the private build: starts empty with clear empty states, rule created by typing, completion recorded by typing, profile and rating saved, data survives a reload.
- Regression: t1, t2, t4, t14 to t22 pass; t3 keeps its one known false alarm (a person's name passing through the translator).
- Not tested: Excel, Word or Power BI opening the downloads, Safari, Firefox, real phones, two devices.

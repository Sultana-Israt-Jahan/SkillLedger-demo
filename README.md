# SkillLedger: Training Management System

A training register and dashboard for Learning & Development (L&D) managers.
A personal HR-technology project by Sultana Israt Jahan, started as an "AI in HR" capstone. All data in this demo is fictional.

**Live demo:** https://Sultana-Israt-Jahan.github.io/SkillLedger-demo/

**Status:** Completed. Version 7.9 is the final public demo. No further development is planned here (see [Possible next steps](#possible-next-steps)).

![Dashboard](dashboard.png)

## Core features

- Logs each training with 15 fields: title, dates, times, duration, type, scope, facilitator, learning targets, competencies, participants, venue, cost, feedback score and key improvements.
- Calculates duration automatically as (end time − start time) × number of days. A manual override is shown as "Manual" and can be reset.
- Handles sessions that end after midnight with an explicit "Ends next day (+1)" tick, and keeps a time zone per training.
- Sets status automatically: **Upcoming**, **Completed** or **Pending Feedback**.
- Validates input: participants are whole numbers (0 or more), cost is 0 or more, feedback is 1 to 5 with at most one decimal and is rejected outside that scale.
- Register with search, sort, filters and totals.
- Dashboard with KPIs and five clickable charts, financial-year filter and calculated insights.
- Improvement tracker that highlights low feedback scores.
- Export to Excel, CSV, Word, PDF (print) and a JSON backup.
- Owner passcode, viewer codes, lock states and a login log.
- English and Bangla interface, three themes, built-in user manual.

### What is new in version 7.9

- **Starting with real data**: import skill levels; attendance import adds people who were not nominated; a recommended import order in the manual.

![Import and tools with the new Skill levels card and a preview](import-preview.png)

### What was new in version 7.8

- **Deeper analysis**: quarters, year-on-year, cost per attended hour, hours per person and top-20% share, hours by grade, no-shows by department, feedback by month, days to first training for joiners, and people with no training in six months.

| Deeper analysis (laptop) | Deeper analysis (phone) |
|---|---|
| ![Deeper analysis](deeper-analysis.png) | ![Deeper analysis on phone](deeper-analysis-phone.png) |

### What was new in version 7.7

- **Annual report**: one report for a financial year with automatic highlights, department reach, best rated trainings, plan and budget, compliance, skill gaps, cases, development plans, onboarding, certificates and trainers; management comments; PDF, Word, Excel and CSV.

| Annual report (laptop) | Annual report (phone) |
|---|---|
| ![Annual report](annual-report.png) | ![Annual report on phone](annual-report-phone.png) |

### What was new in version 7.6

- **Certificates**: certificates of completion for everyone who attended a training, with number, check code, optional expiry and printed signatory; download as PNG or SVG; status and revoke.

| Certificates (laptop) | Certificates (phone) |
|---|---|
| ![Certificates](certificates.png) | ![Certificates on phone](certificates-phone.png) |

| One certificate |
|---|
| ![Certificate](certificate-view.png) |

### What was new in version 7.5

- **Onboarding**: a 90-day checklist for every new joiner (Day 1, Week 1, Month 1, Day 60, Day 90) with owners and due dates, a buddy, progress and a Behind flag. Employees tick their own steps in My learning.

| Onboarding (laptop) | Onboarding (phone) |
|---|---|
| ![Onboarding](onboarding.png) | ![Onboarding on phone](onboarding-phone.png) |

| One checklist |
|---|
| ![Checklist](onboarding-checklist.png) |

### What was new in version 7.4

- **Development plans**: a personal plan for each person (growth aim, strengths, up to eight goals with competency, levels, how, due date and linked training), started from skill gaps, agreed with the line manager and visible to the employee in My learning. Progress updates when linked trainings are attended.

| Development plans (laptop) | Development plans (phone) |
|---|---|
| ![Development plans](idp.png) | ![Development plans on phone](idp-phone.png) |

| One plan | Create or edit |
|---|---|
| ![Plan](idp-plan.png) | ![Form](idp-form.png) |

### What was new in version 7.3

- **Trainers and vendors register**: who they are, what they teach, what they charge, and how their sessions scored (matched from the Register by facilitator name). Plan items can name their trainer. CSV, Excel and Power BI table.

| Trainers and vendors (laptop) | Trainers and vendors (phone) |
|---|---|
| ![Vendors](vendors.png) | ![Vendors on phone](vendors-phone.png) |

### What is new in version 7.2

- **Annual training plan and budget**: plan the year from evidence (compliance, skill gaps, problem cases), set a budget by department, link each item to its training, and compare plan with what was spent. Download as CSV or Excel; included in the Power BI pack.

| Annual plan (laptop) | Annual plan (phone) |
|---|---|
| ![Plan](plan.png) | ![Plan on phone](plan-phone.png) |

### What is new in version 7.1

- **Phone-safe charts** and even card layout. **Reach by department** (none, 1, 2, 3+ trainings) with a named list **Who has not been trained**.
- **Home** shows what needs me today by role; **Dashboard** has a *Problems to solutions* view.
- **Cases**: editable 5-Whys question bank, *Ask AI (copy prompt)*, signature images instead of fingerprints in approval and closing tables, comments typed online or on paper with the scan shown inline.

| Home: what needs me today | Problems to solutions |
|---|---|
| ![Home](home.png) | ![Problems](problems.png) |

| Reach by department | 5 Whys in a case |
|---|---|
| ![Reach](insights-reach.png) | ![5 Whys](case-form.png) |

### What is new in version 7.0

- **Problem cases**: find the root cause first, then choose the action. A case can be about one person, a team or a department. It carries the problem, evidence, root causes, the action plan (training is only one of the options), owner and executors, dates, budget and a success measure.
- **Staged approval with passcode signatures**: proposal (owner, HR, team head, division head, management) and closing report (owner, team head, division head, HR, management). Each signature stores name, role, time and a chained fingerprint; an integrity check shows if anything changed afterwards. It is an internal approval, not a government-recognised digital signature.
- Execution record, 30/60/90 day follow-ups, closing report, locked approved copy, Print / PDF, downloadable report, hand-signed scan attachments, case history and register download.
- History insight: root causes found, actions chosen and outcomes of closed cases. Case privacy: only the owner, the heads concerned, HR and the Owner see a case; employees see only their agreed plan.

| Cases overview | A closed case |
|---|---|
| ![Cases](cases.png) | ![Closed case](case-closed.png) |

| Signing | New case |
|---|---|
| ![Signing](case-sign.png) | ![New case](case-form.png) |

### What is new in version 6.2

- **Compliance tracking**: HR sets rules for mandatory training (for example Workplace Safety every 12 months for Operations). Each person is Compliant, Due soon, Expired, Not completed, or a New joiner not yet due. A training attended (and passed, where there is an assessment) counts, and HR can record completions from before the system. Anyone already nominated to an upcoming training shows as Booked. Tiles, charts by rule and by department, the next 90 days of expiries, filters, and CSV or Excel downloads that follow the filters.
- **Skill-gap matrix**: role profiles say which level (1 Awareness to 5 Expert) each competency needs for a designation, a department or everyone. HR and line managers rate people; the system never guesses a level from attendance. Matrix of current over required, average gap by department and competency, people below required by competency, and the upcoming trainings that can close each gap.
- Employees see their own mandatory training and skills in My learning. Heads and line managers see their own people. Both tables are in the Power BI data pack (now six tables).

| Compliance | Skill-gap matrix |
|---|---|
| ![Compliance](compliance.png) | ![Skill-gap matrix](skills.png) |

### What is new in version 6

- **Employee profile**: joining date, grade, employment type, location, line manager, email. Safe forms with checks under each field; the same checks apply to CSV and Excel import.
- **Reports with filters**: department, section, team, trainer, type, status, one training. The download matches what you see.
- **Training dates and status**: start, end, "In progress", "Starts in 5 days", "Day 2 of 3", progress bar.
- **Training impact**: Kirkpatrick levels 1 to 4, KPI before and after, ROI, effectiveness index, outcome sheet per training.
- **Insights page** with charts you can also download as pictures, and visual dashboards for employee, line manager and trainer.

| Insights | Training impact |
|---|---|
| ![Insights](insights.png) | ![Training impact](training-impact.png) |
| ![More charts](insights-charts.png) | ![Phone](insights-phone.png) |
| ![Employee page](employee.png) | ![Line manager](manager.png) |
| ![Trainer page](trainer.png) | ![People](people.png) |
| ![Register](register.png) | ![Reports](reports.png) |
| ![Login](login.png) | ![Access](access.png) |

## Demo and full version

This public page is a **demo build of the full system**. Every screen and feature is the same as in the full version: add and edit training, register, dashboard, improvement tracker, exports, access control, settings and the manual. In the demo only the data differs:

- It opens with 12 fictional records.
- Typing is locked. To try the form, pick a demo example (valid ones, and ones that trigger the checks such as a score of 6 or a session ending after midnight without the tick).
- Changes last only until the page is reloaded, and nothing is stored or sent anywhere.

The full version is developed privately and shown on request.

## Accounts and portals (version 5)

The demo opens on a login page with fictional accounts (tap one, then Enter). Employees see only their own page; line managers their team; trainers their own trainings and a place to submit feedback by text or file; HR sees everything. Reports can be set to a month, a year or a month-to-month range, and an L&D scorecard summarises coverage, hours, cost and pass rate by department.

## Try it

1. Open the live demo (or open `index.html` in a browser).
2. Open **Add training**, pick a demo example and save it. Try the examples under "Shows a check" to see validation.
3. Explore the register, dashboard, improvement tracker, exports and the user manual.

## Honest limits

- Data stays in your own browser. Nothing is sent to a server, and nothing is shared between visitors.
- The passcode and viewer codes are checked inside the browser. They keep casual visitors out but are not bank-level security. Use fictional data only.
- A KPI that moves after training shows association, not proof. Benefit figures are estimates entered by HR.
- There is no email or SMS, no live exchange rates and no sync between computers.
- Case approvals are checked inside one browser; approvals by several people on different devices need the server version. Attached files are limited to 400 KB each.
- Compliance and skill levels come only from what HR and managers record plus attended trainings. Skill levels can be imported in bulk (version 7.9); bulk import of past compliance completions is not available.
- Tested in Chromium only (see [test report](TEST_REPORT.md)).

## Possible next steps

These are suggestions, not commitments. The demo is a complete single-user tool that runs in the browser.

- For teams that want to run it with shared data: connect a free-tier backend (for example Supabase) with real sign-in, so several people use one dataset.
- A Power BI dashboard built on the data pack.
- Bulk import of past compliance completions.
- Bangla wording review by a native reviewer.

## How it was built

The system was designed and specified by the author and built with AI assistance (Claude). Requirements, decisions, review of every result and the test plan are the author's; the AI wrote and tested the code against that plan. The prompt log and verification notes are kept with the project and available on request.

## Author

Sultana Israt Jahan. MSc in Biotechnology and Genetic Engineering; PGD in Applied Human Resource Management (ongoing).

See [CHANGELOG](CHANGELOG.md) for versions and [LICENSE](LICENSE) for terms of use. More of my work: [github.com/Sultana-Israt-Jahan](https://github.com/Sultana-Israt-Jahan).

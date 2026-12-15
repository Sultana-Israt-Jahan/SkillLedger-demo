# SkillLedger changelog

## v7.9.0 (starting with real data)
- **Import skill levels**: new card in Import and tools with columns Employee ID, Competency, Level (1 to 5). Unknown employees, competencies not in your list, levels outside 1 to 5 and repeated pairs are shown as problems and skipped; nothing changes until you press Apply.
- **Attendance import now adds people who were not nominated yet**, so past trainings can be loaded from a simple list (training code, employee ID, Present, Absent or Nominated). Inactive employees, unknown IDs and repeated rows are reported.
- Manual chapter 16 now gives the order for starting with real data: employees, trainings, attendance, skill levels, results. Dates may be written 2026-03-15, 15/03/2026 or 15 Mar 2026.
- Honest limits: the import reads CSV and .xlsx (not old .xls), up to 2 MB per file; it cannot import plans, certificates or cases (these are created inside the system).

## v7.8.0 (deeper analysis, real-data start)
- **Deeper analysis** page (HR and Owner), for the chosen financial year and based on trainings that have ended: quarter by quarter; comparison with the year before (appears when two years of data exist); cost per attended hour for in-house, external, domestic and international training; learning hours per person with the share taken by the top 20%; average hours by grade; no-shows by department; feedback by month against the low-score line; days from joining to first training; and people with no training in six months. Each chart has a data table and PNG download.
- Not shown on purpose: training versus people leaving, because the system does not record leaving dates.
- **Private (real data) file fixed**: the Welcome screen no longer ticks "load fictional test records" by default and no longer says all data is fictional. New Owner button **Erase everything and start empty** (Settings, Data and backup) for anyone who loaded test records. Printed reports say "Confidential: contains employee information" in the private file; Terms of use show a personal-data note instead of the demonstration note.
- Manual chapter 30 (EN/BN), Terms of use now chapter 31. Bangla text has not yet been reviewed by a native speaker.

## v7.7.0 (annual report)
- **Annual report** page (HR and Owner): one document for a financial year. It brings together trainings, attendances, hours, reach and cost; reach by department; best rated trainings; plan and budget; compliance; skill gaps; cases, development plans, onboarding and certificates; best rated trainers and vendors.
- A list of **highlights** is written automatically from the numbers. HR adds **Management comments** in their own words; they appear in the report.
- **Print or save as PDF**, **Word (.doc)**, Excel and CSV.
- Manual chapter 29 (EN/BN), Terms of use now chapter 30. Bangla text has not yet been reviewed by a native speaker.
- Honest limits: training numbers count trainings that started in the year, and attendances, hours and cost count only trainings that have ended; compliance, skill gaps, development plans and certificate status show today's position, not year end; the Word file is a simple document, not a designed one.

## v7.6.0 (certificates)
- **Certificates** page (HR and Owner issue and revoke; heads and managers see their own people; employees see theirs in My learning). HR picks an ended training and a validity (no expiry, 6, 12, 24 or 36 months) and issues certificates to everyone marked present; nobody gets two.
- Each certificate has a number (CERT-year-0001), a check code, the training with dates, hours and facilitator, an optional expiry date and a printed signatory (set under **Signatory**). Download as **PNG** or **SVG** and print.
- Status Valid, Expiring soon (60 days), Expired or Revoked; revoked certificates carry a REVOKED stamp and a reason. **Check a certificate** compares a code with those issued here.
- CSV and Excel download. Power BI pack now has twelve tables plus ReadMe (new: Certificates). Manual chapter 28 (EN/BN), Terms of use now chapter 29. Bangla text has not yet been reviewed by a native speaker. Demo has 124 fictional certificates.
- Honest limits: the check code is an internal reference check, not legal or public proof; the certificate has a printed name, not a handwritten signature; everything lives in this browser until the server version exists.

## v7.5.0 (onboarding)
- **Onboarding** page (HR, Owner, heads and line managers for their own people). A 90-day checklist for each new joiner with 13 standard steps in five phases (Day 1, Week 1, Month 1, Day 60, Day 90). Each step names who does it (HR, manager, employee or buddy) and a due date.
- People who joined in the last six months without a checklist are listed at the top with **Start onboarding** (start date and buddy). Steps can be added, and open steps removed.
- Manager or HR ticks steps; the employee sees **My first 90 days** in My learning and ticks only their own steps. *Complete a first training* ticks itself after attendance. Status On track, Behind or Completed; past-due steps flagged.
- CSV and Excel download. Power BI pack now has eleven tables plus ReadMe (new: Onboarding). Manual chapter 27 (EN/BN), Terms of use now chapter 28. Bangla text has not yet been reviewed by a native speaker. Demo has five fictional checklists.
- Honest limits: the standard steps are fixed for now (edit per person); checklists live in this browser until the server version exists.

## v7.4.0 (individual development plans)
- **Development plans** page (HR, Owner, department heads and line managers for their own people). One plan per person: where they want to grow, strengths, review date and up to eight goals. Each goal has a competency, level now and target, how it is learned (training, coaching, mentoring, stretch task, self study, job rotation), a due date and an optional linked training.
- **Fill from skill gaps** starts the plan from the person's biggest gaps in the skill matrix and links the next planned training for that competency.
- **Agreement**: the manager agrees the plan; changing an agreed plan sets it back to draft. The employee sees the agreed plan in My learning, can comment and confirm they have read it.
- **Progress**: a goal is done when the manager ticks it, or automatically when the linked training has ended and the person attended. Past-due goals are flagged. Status: Draft, Agreed, In progress, Completed.
- CSV and Excel download. Power BI pack now has ten tables plus ReadMe (new: IDP). Manual chapter 26 (EN/BN), Terms of use now chapter 27. Bangla text for new screens has not yet been reviewed by a native speaker. Demo has eleven fictional plans.
- Honest limits: managers do not see their own plan on this page (HR does); plans live in this browser until the server version exists.

## v7.3.0 (trainers and vendors register)
- **Trainers and vendors** page (HR and Owner). One register for internal trainers, freelancers, training companies and institutes: name, type, company, phone, email, usual rate and unit, status (Active, Paused, Do not use), topics or competencies taught, notes.
- **Learns from your trainings**: trainings are matched to a trainer by the facilitator name, so each row shows trainings given, average feedback, participants, cost per participant and last training, with a flag for low scores. Open a trainer to see every training delivered and any annual-plan items. Facilitator names in trainings that are not on the register are listed with Add to register.
- **Chart** of feedback by trainer or vendor (red below your low-score line) with a data table.
- **Annual plan** items can name their trainer or vendor; Do not use is not offered.
- CSV and Excel download. Power BI pack now has nine tables plus ReadMe (new: Vendors).
- Manual chapter 25 (EN/BN), Terms of use now chapter 26. Bangla text for all new screens (wording not yet reviewed by a native speaker). Demo has six fictional trainers and one unregistered facilitator.
- Honest limits: the match depends on one spelling of the name; feedback is participants' score, not an assessment of the person; details live in this browser until the server version exists.

## v7.2.0 (annual training plan and budget)
- **Annual plan** page (HR, Owner; heads of department see their own department, read only). Pick the financial year and plan items with department (or shared), source, month, people, hours, type, planned cost, status and a note.
- **Suggested from the evidence**: compliance rules with people expired or due soon, competencies where people are below the required level, and open cases whose action includes training. Nothing is added unless you press Add to plan; items already planned are not suggested again.
- **Budget by department** (plus a shared line): budget, planned, spent, left, and an Over budget flag. Charts for budget used by department and plan by month, each with a data table.
- **Link to the real training**: choosing a training from the register turns the item into Scheduled or Delivered and takes Spent from that training's cost.
- **Download**: plan and budget as CSV or Excel for the selected year. Power BI pack now has eight tables plus ReadMe (new: Plan).
- Manual chapter 24 (EN/BN), Terms of use now chapter 25. Bangla text for all new screens (wording not yet reviewed by a native speaker). Demo has ten fictional plan items and department budgets.
- Honest limits: Spent counts only linked trainings; plans and budgets live in this browser until the server version exists; trainers or vendors, individual development plans, onboarding and certificates are still to come.

## v7.1.0 (polish: phone-safe charts, who was reached, daily to-do, 5-Whys, signature images)
- **Charts**: every chart now sizes itself to the screen, so text stays readable on a phone; cards no longer stretch to uneven heights on laptop or tablet.
- **Reach by department** replaces "Who got trained: coverage by department". It shows, for each department, how many people attended none, 1, 2 or 3 or more trainings in the chosen period, with a data table. New list **Who has not been trained**: name, department, team, joining date and last training. Heads and managers see only their own people.
- **Home**: a **What needs me today** panel by role (signatures waiting, follow-ups due, cases past due date, compliance expiring and overdue, feedback pending), each number links to its page. Smaller welcome banner; quick-action tiles are the same size.
- **Dashboard**: new view **Problems to solutions** (open cases, closed and resolved share, follow-ups due, compliance rate, average skill gap, root causes, actions chosen, action against root cause).
- **Cases, 5 Whys**: a built-in, editable question bank per root cause. Questions follow the causes ticked; answers are saved with the case and printed in the report. Add your own questions per case; HR and the Owner can edit the bank. **Ask AI (copy prompt)** builds a ready prompt from the case and answers so far to paste into any AI chat (no AI runs inside the page; it is a static page with no server).
- **Signatures**: each signer draws or uploads a signature image once (remembered on that browser) and it appears in the approval and closing tables and in the report. The fingerprint moved to a small "Integrity details" line. The image is part of the signed fingerprint.
- **Comments**: per step, typed online or written on paper with the scan attached; the scan shows inline next to the step and in the report. Attachments show inline previews (images) or open in a new tab (PDF).
- Bangla text for all new screens (wording not yet reviewed by a native speaker). Version number 7.1.0.
- Honest limits: a drawn signature is an internal approval, not a legal digital signature; signatures and the question bank live in the browser that holds them until a server version exists; scans stay small (400 KB).

## v7.0.0 (problem cases: root cause first, staged approval, signed closing report)
- **Cases**: new page. A case records a problem (one person, a team or a department), the evidence, the root causes found (ten cause types, method used, how it was found), the action chosen (training, coaching, recognition, process change, tools, role or workload change, support, policy or communication, or no action), the person responsible, who carries it out, dates, budget, how success is measured, baseline and target, and optional linked trainings. While actions are chosen, the page shows what earlier cases with the same cause tried and how closed cases ended (facts, not advice).
- **Approval chains**: proposal = owner, HR review, team head, division head, management (team head skipped for a department case). Closing report = owner, team head, division head, HR, management. Steps are signed in order. A reviewer can return a case with a comment; management can reject a proposal; the Owner can sign on behalf of an absent role and it is marked.
- **Signing**: the person re-enters their own passcode; the system stores name, role, time and a chained fingerprint of the content. An Integrity check shows if anything changed after signing. This is an internal approval, not a government-recognised digital signature, and the pages say so.
- **Execution and follow-up**: record what was done, by whom and the cost; marking execution complete schedules 30, 60 and 90 day checks. Then the closing report (outcome, results against target, what worked, lessons), closing approval, lock, and an approved copy stored with the case.
- **Documents**: Print / PDF and a downloadable report (HTML) for any stage; the approved copy is frozen at closing. Hand-signed scans or evidence (PDF, JPG, PNG, up to 400 KB each) can be attached. Case history downloads as CSV; the case register downloads as CSV or Excel and follows the filters.
- **Insights**: root causes found, actions chosen with closed-case outcomes, and a heat map of which action was chosen for which root cause.
- **Privacy**: a case is visible only to its owner, the team head and division head concerned, HR and the Owner. Employees see only the agreed support plan in My learning. Trainers and viewers see no cases. Nobody can open a case about themselves except HR.
- "Open a case" shortcuts from Skills (closing the gaps) and Compliance (rules).
- Power BI pack now has seven tables plus ReadMe (new: Cases, HR only). Manual chapter 23 (EN/BN), Terms now chapter 24. Bangla text for all new screens (wording not yet reviewed by a native speaker).
- Honest limits: approvals by several people on different devices need the server version; attachments are small because browser storage is small; history shows what was tried, not what caused the result.

## v6.2.0 (compliance tracking and skill-gap matrix)
- **Compliance**: new page. HR adds rules (name, competency that satisfies it, validity in months or one-off, warning period, department or everyone, grace days for new joiners). Status per person and rule: Compliant, Due soon, Expired, Not completed, New joiner not yet due, plus Booked when already nominated to an upcoming training. A training counts when the person was present (and passed, if it has an assessment); HR can also record a completion date for older training. Tiles, compliance by rule, expired or not completed by department/team/designation, next 90 days, filters, CSV and Excel that follow the filters.
- **Skills**: new page. Role profiles (designation in a department, department, or everyone; the most specific wins) set required levels 1 to 5. HR and line managers rate people by tapping a cell; heads and managers can rate only people in their scope, never themselves; employees cannot rate. Matrix of current over required, heat map of average gap, people below required by competency, Closing the gaps with upcoming trainings, CSV and Excel.
- Employees see My mandatory training and My skills compared with my role in My learning; heads and managers get summary cards in Team view and the two pages for their own people. Employees and trainers are redirected away from the two pages.
- Power BI pack now has six tables (new: Compliance, SkillGap).
- Manual chapter 22 (EN/BN), Terms now chapter 23. Bangla text for all new screens (wording not yet reviewed by a native speaker).
- Honest limits: a level is only what a person rated, never inferred from attendance; no bulk import of past completions or ratings yet; data stays in the browser.

## v6.1.0 (employee sign-in from the database, live roles, Power BI pack)
- Sign-in ID is the Employee ID. In Access, the Owner sets one starter passcode; every employee in People gets an account automatically (also for new, imported and edited employees; inactive employees are switched off). The first sign-in forces a personal passcode. Everyone can change their passcode in Settings. The Owner can reset one account to the starter.
- Roles follow the employee database: a person with people reporting to them gets a Team view (direct and indirect reports); "Head of this department" (new tick in the employee form) shows the whole department. Change Reports to or the tick in People and access follows at the next page load.
- New joiners (first 90 days): the Insights table now lists every new joiner with attended, nominated and status, not only the untrained.
- "Download data for Power BI": Excel with Employees, Trainings, Participation and KPIs as keyed tables plus a ReadMe on relationships.
- Manual chapter 21 (EN/BN). Honest limit: data and accounts live in the browser that holds them; other people can sign in only there until a server version exists. A common starter passcode is weak by nature, so it is limited to the first sign-in.

## v6.0.0 (employee profile, safe forms, report filters, dates, training impact, Insights)
- **Employee database**: each person now has joining date, grade, employment type (Permanent, Contract, Probation, Intern, Part-time), location, line manager and work email. Time with us and a "New" tag (first 90 days) are calculated from the joining date. People table has new columns and filters (type, time with us).
- **Safe forms**: the employee form checks every field before saving and shows the problem under the field (real date, not before 1960 or over a year ahead, valid and unique email, manager picked from the list, no reporting loop, length limits). Department, section, team, grade and location are matched to existing spelling. Possible duplicate names ask for a second Save. Import (CSV and Excel) uses the same checks, accepts 2024-03-15, 15/03/2024, 15.03.2024, 15 Mar 2024 and Excel dates, links managers by ID or name, and shows row errors. New sample template. Export (CSV, Excel) includes all new fields.
- **Reports**: filters by department, section, team, trainer, type, status and one training. CSV, Excel and PDF downloads now follow the filters and print the period and filters used. By-training report shows start date, end date and status. With a department filter, only that department's nominees and their exact cost share are counted.
- **Dates and indicators**: new status "In progress". Register and Training file show "Starts in N days", "Day X of Y, ends in N days", "Ended N days ago" with a progress bar.
- **Training impact**: in every Training file, HR can enter applied-on-the-job %, estimated money benefit and up to four KPIs (before, after, target, optional comparison group). The system shows Kirkpatrick levels 1 to 4, ROI, an effectiveness index and a verdict, and downloads a one-training outcome sheet (CSV, Excel, PDF).
- **Insights page**: evidence by Kirkpatrick level, outcome explorer for one training, nomination-to-pass funnel, KPI change, ROI, most and least effective trainings, coverage by department, department by month heat map, learning by time with the company, new joiners not yet trained, hours by grade. Every chart has a data table view and a PNG download.
- **Role dashboards**: Employee (attendance donut, test scores with pass mark, upcoming and running trainings), Line manager and Head (12-month coverage, hours per person, tenure, people needing attention, new joiners), Trainer (feedback and pass rate per training, attendance, schedule).
- Demo data now carries joining dates, KPIs, applied % and benefits (fictional). Bangla text for all new screens and manual chapters 18 to 20 (wording not yet reviewed by a native speaker).
- Honest limits: a KPI that moves after training shows association, not proof; benefit is an HR estimate; missing data is shown as missing. Data still lives in the browser; roles and passcodes are enforced in the browser only.

## v5.1.0 (header, recovery, Access panel, Excel import)
- Header redone: on desktop one clean row (Home, Dashboard, Register, Add training, People, Reports, More). On phones only the logo and a menu button show; language and Sign out moved inside the menu, which scrolls if it is long.
- Wrong passcode: after 5 tries the form locks with a live countdown ("Try again in 27 seconds"), buttons disabled, and the lock survives a page reload.
- Forgot the Owner passcode: a recovery key is made at first setup (shown once) and can be made later in Access. "Forgot the passcode?" on the sign-in page takes the key and sets a new passcode. Without a key, the only way is clearing site data and restoring a backup file (explained on the page).
- Passcode history: dates of when passcodes were made, changed or reset (Owner and accounts). Old passcodes can never be shown because they are stored scrambled; this is explained in Access.
- Access panel split into collapsible sections: System state, People accounts, Access codes, Owner passcode and recovery, Passcode history, Logins, Recent activity.
- People can be added one by one, by CSV, or by Excel (.xlsx, first sheet). Training nominees can be chosen by department, section, team, search, or by typing employee IDs.
- Storage meter in Settings; clear messages when the browser is full.

## v5.0.0 (Phase 5: ID and passcode accounts, portals, trainer feedback, report periods)
- Passcode boxes everywhere (setup, login, change passcode, ID login) have a Show/Hide button. Wrong-passcode messages are clearer, and the Welcome screen now explains what it means if it appears again (the browser did not keep the data).
- Sign in with ID and passcode. Owner makes accounts on the Access page for HR Manager, HR Executive, Head, Line manager, Employee and Trainer; passcodes are random, stored hashed, shown once. One click creates accounts for all employees or all trainers, with a CSV to hand out; New passcode, Revoke and Delete per account. Five wrong tries lock the form for 30 seconds.
- Employee page: own trainings, attendance, results, the questions with their own answers (Review answers) and the trainer's notes about them. Line manager and Head: own team or department, plus own learning when an employee is linked. A route guard stops an employee or trainer from opening other pages by typing the address (fixed: an employee could open Team view of themselves).
- Trainer portal: only trainings where the facilitator name matches; participant feedback, comments and assessment results, never costs. Per-participant note and rating (employee sees it), and a report as text and/or files (Excel, CSV, PDF, Word, text; 500 KB each; CSV and text shown as text). HR reads and downloads them in the Training File.
- Reports period: All time, Financial year, Calendar year, One month, Month to month; the chosen period is shown under the table and applies to every export. New report: L&D scorecard by department (coverage, hours per employee, cost per employee, cost per hour, attendance, pass rate).
- Demo now opens on a real login page listing fictional demo accounts; one tap fills and signs in. Role switcher replaced by Sign out so the demo behaves like the full version.
- Assessment results keep each person's answers (older results show no review). Manual chapter 17 added (EN/BN), chapters 12 updated.
- Honest limits: IDs and passcodes are checked inside the browser (casual security, not server security); an account works only in the browser holding the data; uploaded files are stored, not read (except CSV/text); HR Manager and HR Executive have the same permissions (title only); only the Owner creates accounts. Bangla text has not yet been reviewed by a native speaker.

## v4.0.0 (Phase 4: import, merge, follow-up, Lumi)
- Import and tools page: CSV import with template download and a preview before anything changes. Employees, trainings, attendance and assessment results (paper or offline exams). Problem rows are listed and skipped; duplicates are caught.
- Merge from another device (optional sync without a server): export a sync pack (no passcodes), merge on another device; newer training copies win, people and codes are not overwritten, code clashes get a new code. Every change now stamps the training's updated time automatically.
- Follow-up kit per training: messages in English or Bangla (reminder, personal assessment links, absent, thank-you and feedback, below pass mark), who needs a follow-up, print.
- AI helper prompts (improvement ideas, draft questions, short report paragraph): ready-to-paste text with no names. Nothing is sent anywhere. Paste questions adds assessment questions from text.
- Custom Lumi: Owner can rename Lumi, pick a colour and set a welcome line on Home.
- Manual chapter 16 (EN/BN). Demo: sample buttons replace file picking, so visitors can try every importer without entering their own data.
- Honest limits: sync is by file, not live; no direct AI connection (prompts are pasted by you); import is CSV only; trainings import expects English values (In-house/External, Domestic/International).

## v3.0.0 (Phase 3: roles, assessments, portal)
- Roles by access code (Access page): HR, Head of department, Line manager, Employee, Viewer, plus the Owner. HR edits trainings, people, attendance and assessments but cannot open Access. Heads and managers see only their department/team in Team view. Employees see only their own learning in My learning. Codes can be revoked or expire.
- Assessments per training: multiple-choice questions with marks, pass mark (default 60%), grace period. Window opens at the training start and closes at end + grace, in the training time zone.
- One-time assessment links per nominee (copy, copy all, CSV export, replace/new link for another attempt). The link page works without signing in, scores on submit, shows pass/fail and cannot be reused.
- HR can enter marks by hand. Full exam history per person (People history, My learning) with attempts. Questions lock once results exist.
- Reports: separate Assessments section (by training, employee, department). Excel register export gains an Assessments sheet.
- Existing data upgrades automatically. English and Bangla; manual chapters 13-15.
- Demo build: a View as switcher shows each role; fictional access codes are listed on the Access page.
- Honest limits: roles and links are enforced inside this browser, so they keep ordinary users in their lane but are not server security; a link only works in the browser that holds the data (a server comes later); no email/SMS.

## v2.0.0 (Phase 2: people, attendance, cost)
- People page: employee directory (ID, name, designation, department, section, team, home time zone, active). Add/edit/delete; an employee nominated anywhere cannot be deleted (mark inactive instead). Per-person history. CSV export. 40 fictional employees in the test data.
- Nominees on the training form (search, department/team filters, overlap warning, "use as registered participants").
- Training File per training: attendance (Present/Absent, bulk buttons, only from the start date), check-in code, KPIs, print/PDF and CSV.
- Check-in page: employee ID + training code, valid from start to end date, works on this device only.
- Cost sharing: total cost split equally among nominees; absent people still carry their share; manual shares with automatic split of the rest (cannot exceed the total; cents are exact).
- Reports: by training, trainer, employee, team, section, department; all time or financial year; totals; CSV, Excel, PDF. Excel register export gains Employees and Nominations sheets.
- Existing v1 data is upgraded automatically (empty directory, no nominees). English and Bangla, manual chapters 10-12 added.
- Demo build: same code, fictional data, demo date 9 Dec 2026 so a training is running for the check-in demo.
- Known limits: data in this browser only; check-in and passcodes are checked in the browser (casual security); no email/SMS; assessment links, employee portal and roles come in Phase 3.

## v1.1.0
- Added a demo build for public pages. It has the same screens and features as the full build; only the data differs (12 fictional records, typing locked, examples to enter, nothing stored). Built from the same source, so the full build is unchanged.
- Watermark "SIJ - SkillLedger" (author initials) shown faintly on every screen, including the login screen, and restored automatically if removed or hidden.
- Watermark and copyright line added to PDF/Word reports, the Excel Summary sheet, the last row of the CSV export and the JSON backup.
- Honest limit: the watermark is part of the page code. It deters casual reuse and shows origin; it cannot stop someone who edits the source.

## v1.0.0 (Phase 1: rubric core)
- 15-field training form with validation (whole-number participants >= 0, cost >= 0, feedback 1-5 with at most 1 decimal, rejected outside the scale, only after the end date).
- Duration: auto = (to - from) x days; manual override shows "Manual" with a reset button. Time zone per training and "Ends next day (+1)" tick instead of a midnight rule.
- Automatic status: Upcoming / Completed / Pending Feedback.
- Register: search, sort, filters, totals, detail view; mobile card layout.
- Dashboard: KPIs, 5 clickable charts (month, mix, facilitator with low line, cost vs score, low/pending), views, customize, financial-year filter, insights.
- Improvement tracker with low scores highlighted.
- Export: Excel, CSV, Word, PDF (print), JSON backup; restore.
- Access: Owner passcode, viewer codes, lock states, login log, activity log.
- Settings, themes (Mist/Sand/Dusk), English/Bangla, in-app manual with PDF, Terms.
- 12 fictional test records. Locked copyright footer.
- Known limits: data in this browser only; passcodes checked in the browser (casual security); no sync; Locked freezes everyone including the Owner.

# Feature Intake: Automated Schedule Generation (MVP)

## Metadata

- **Feature request title:** Automated schedule generation from teacher availability + student demand
- **Requester / stakeholder:** Swim school admin team (named owner TBD)
- **Target users:** Scheduling admins (primary), instructors (availability input), front desk (secondary visibility)
- **Context:** Weekly class scheduling across 12 lanes, 4 level families (Mini, Junior, Glider, Pro), plus support-role coverage
- **Deadlines / constraints:** MVP scope only — generate a draft schedule and let admins edit it; no full automation of re-planning yet

## 1) Problem Definition (Required First)

- **Problem statement:**
  - **What is happening today:** Teacher availability lives in one app, student enrollment lives in another app, and the connection between teacher → lane → students → timeslot is done entirely by hand.
  - **Why this is a problem:** Manual matching is slow, error-prone, and must be redone from scratch whenever availability or enrollment changes. There is no system enforcing ratios, lane rules, buffer policy, or role coverage.
  - **Who is impacted:** Scheduling admins (heavy manual effort), instructors (late/unclear assignments), families (classes that can't be staffed), front desk (fielding change requests without a source of truth).
- **Evidence / signals:**
  - Qualitative: Admins report the teacher-to-lane-to-student mapping is 100% manual today.
  - Qualitative: High teenage/college-student turnover means availability churn is constant.
  - Quantitative: Baselines not yet captured (hours spent per schedule cycle, unfilled class count) — see Open Questions.
- **Current workaround:**
  - Admins read availability from one system, enrollment from another, and assemble the schedule manually in spreadsheets each cycle, starting from a blank page.
- **Business impact of not solving:**
  - Recurring admin hours lost per scheduling cycle.
  - Classes with enrolled students risk going unstaffed or being staffed non-compliantly with ratio/lane rules.
  - Buffer capacity for last-minute makeups gets consumed unintentionally, hurting the flexibility the school markets.
- **Out of scope (MVP):**
  - Automatic re-plan/optimization when a teacher drops (alerting and manual edit only).
  - Payroll, timeclock, billing, and parent-facing enrollment changes.
  - Two-way write-back into the existing availability or enrollment systems.
  - Direct API integration with the existing availability/enrollment apps (MVP uses spreadsheet upload).
  - In-app availability entry forms for teachers (MVP collects availability via spreadsheet).
  - Front desk shift scheduling.

## 2) Desired Outcome

- **User outcome:**
  - Admin starts from a generated draft schedule rather than a blank page, then edits exceptions.
  - Teachers submit availability once, in-app, and see their assignments.
- **Business outcome:**
  - Every class with enrolled students gets a qualified instructor and a compliant lane.
  - Planned buffer is preserved so last-minute makeups remain possible.
- **Success metrics:**

| Metric | Baseline | Target | Timeframe |
| --- | --- | --- | --- |
| Admin time per schedule cycle | TBD (est. several hours) | ≤ 30 min of edits on generated draft | Per weekly cycle, within 1 month of launch |
| Enrolled-class coverage | TBD | ≥ 98% of enrolled classes staffed in the draft | Per publish cycle |
| Buffer adherence | TBD | ≥ 85% of classes at or below the configured utilization cap | Per publish cycle |
| Draft accepted with ≤ 5 manual edits | 0% (no draft exists) | ≥ 70% of cycles | Within 2 months of launch |

## 3) Proposed Solution (High-Level)

- **Solution summary:**
  - Ingest teacher availability and student enrollment (level + timeslot), then generate an editable draft schedule that assigns instructors to lanes and timeslots while respecting ratios, lane rules, buffer policy, and role eligibility.
- **Key user flow changes:**
  1. **Spreadsheet upload:** Admin uploads four sheets — availability, demand, role eligibility, and pairing preferences (see [Input Schemas](#input-schemas)). System validates and reports row-level errors before generation.
  2. **Admin configuration:**
     - **Planning horizon:** 4-week rolling plan (matches monthly enrollment), regenerated weekly.
     - **Freeze window:** current week + next week locked; edits require explicit override.
     - **Buffer policy:** default fill target of **85% of level capacity** (configurable 70–100%); scheduler will not exceed the cap without an explicit admin override.
     - **Pairing preference strength:** global default (off / prefer / strongly prefer), overridden per pairing by the `pairing_preferences` sheet.
     - **Role eligibility:** sourced from the `role_eligibility` sheet; admins can edit flags and `teachable_levels` in-app after import.
  3. **Generate draft:** Admin runs generation and receives a lane-by-timeslot grid with assignments plus an exceptions list.
  4. **Edit and publish:** Admin drag/drop reassigns; system re-validates rules live and blocks or warns on violations.
- **Dependencies / assumptions:**
  - Availability and enrollment data can be exported from the existing apps into the defined spreadsheet formats (`.xlsx` or `.csv`).
  - Level capacity/ratio rules and lane allocation are configurable and seeded from the product context (Mini 6:1 or 3:1, Junior/Glider/Pro 4:1; lanes 1–6 half lanes for Mini/Junior, lanes 7–11 full lanes for Glider/Pro, lane 12 for adult+child).
  - While every instructor is trained to teach any level, the role eligibility sheet is authoritative and may restrict a given staff member to a subset of levels.
  - `staff_id` and `student_id` are stable identifiers shared across all four sheets.
- **Risks and mitigations:**
  - *Risk:* Insufficient staff for demand → *Mitigation:* clear, ranked exceptions list with the specific gap and suggested fixes.
  - *Risk:* Consistency preference blocks coverage → *Mitigation:* coverage always outranks consistency; consistency is a tiebreaker.
  - *Risk:* Import data quality issues → *Mitigation:* pre-generation validation report for missing levels, ages, or availability.
  - *Risk:* Spreadsheet columns drift or get renamed by users → *Mitigation:* downloadable templates, header validation, and a clear row/column error report.
  - *Risk:* Pairing preferences over-constrain a timeslot → *Mitigation:* preferences are ranked, soft by default, and reported when unmet.

## Input Schemas

All four sheets accept `.xlsx` or `.csv`. Header row is required and matched case-insensitively. Downloadable templates are provided in-app.

### Sheet 1 — `staff_availability`

One row per staff member per available window. Recurring weekly by default; blackout rows override.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| `staff_id` | string | Yes | Stable unique ID; joins to all other sheets |
| `staff_name` | string | Yes | Display only |
| `day_of_week` | enum | Yes | `Mon`–`Sun` |
| `start_time` | time | Yes | 24h `HH:MM`, local |
| `end_time` | time | Yes | Must be after `start_time` |
| `effective_start_date` | date | No | `YYYY-MM-DD`; defaults to horizon start |
| `effective_end_date` | date | No | Blank = ongoing |
| `availability_type` | enum | No | `available` (default) or `blackout` |
| `max_hours_per_week` | number | No | Caps total assigned hours |
| `notes` | string | No | Free text |

### Sheet 2 — `student_demand`

One row per enrolled student per requested class slot.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| `student_id` | string | Yes | Stable unique ID |
| `student_name` | string | Yes | Display only |
| `date_of_birth` | date | Yes | Drives age-band validation for Mini/Junior |
| `level` | enum | Yes | `Mini 1–4`, `Junior 1–3`, `Glider 1–3`, `Pro 1–2` |
| `day_of_week` | enum | Yes | `Mon`–`Sun` |
| `start_time` | time | Yes | 30-min class start |
| `enrollment_start_date` | date | Yes | Monthly enrollment start |
| `enrollment_end_date` | date | No | Blank = ongoing |
| `adult_participation` | boolean | No | Required `TRUE` for Mini 1–2 |
| `priority` | enum | No | `standard` (default) or `makeup` |
| `notes` | string | No | e.g. special assistance flag |

### Sheet 3 — `role_eligibility`

One row per staff member. Boolean role flags plus the levels they are cleared to teach.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| `staff_id` | string | Yes | Joins to `staff_availability` |
| `staff_name` | string | Yes | Display only |
| `eligible_teacher` | boolean | Yes | `TRUE`/`FALSE` |
| `eligible_lifeguard` | boolean | Yes | Certification-gated |
| `eligible_deck_supervisor` | boolean | Yes | |
| `eligible_deck_assistant` | boolean | Yes | |
| `eligible_front_desk` | boolean | Yes | |
| `teachable_levels` | list | Conditional | Required when `eligible_teacher = TRUE`. Pipe-delimited, e.g. `Mini 1\|Mini 2\|Junior 1`. Use `ALL` for full clearance |
| `certification_expiry` | date | No | Lifeguard cert expiry; expired = ineligible on that date |
| `role_priority` | string | No | Preferred role ordering, e.g. `teacher\|deck_assistant` |
| `notes` | string | No | |

### Sheet 4 — `pairing_preferences`

One row per teacher–student pairing preference. Drives continuity, especially for Mini/Junior.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| `student_id` | string | Yes | Joins to `student_demand` |
| `staff_id` | string | Yes | Joins to `role_eligibility` |
| `preference_type` | enum | Yes | `preferred`, `strongly_preferred`, or `avoid` |
| `rank` | number | No | `1` = first choice; used when multiple `preferred` rows exist |
| `start_date` | date | No | Defaults to horizon start |
| `end_date` | date | No | Blank = ongoing; supports "same teacher for N months" |
| `reason` | string | No | e.g. `anxious swimmer`, `special assistance` |

**Preference resolution rules:**
- `avoid` is a **hard** constraint — the scheduler will never make that assignment.
- `strongly_preferred` is honored unless it would leave an enrolled class unstaffed or break a ratio/lane/certification rule.
- `preferred` is a tiebreaker only, applied in `rank` order.
- Coverage always outranks preference; every unmet `strongly_preferred` pairing is surfaced in the exceptions panel with its `reason`.

## 4) Acceptance Criteria (Definition of Done)

- **Functional criteria:**
  - **AC1 — Availability intake:** Given an admin uploads a `staff_availability` sheet matching the defined schema, when the file is processed, then all valid rows are imported and every invalid row is reported with its row number, column, and reason.
  - **AC2 — Demand intake:** Given a `student_demand` sheet, when it is imported, then the system reports total demand per level per timeslot and flags unparseable rows, unknown levels, and age/level mismatches.
  - **AC2b — Eligibility and preference intake:** Given `role_eligibility` and `pairing_preferences` sheets, when they are imported, then role flags, `teachable_levels`, and pairing rules are stored, and any `staff_id`/`student_id` that does not join to the other sheets is reported as an error.
  - **AC2c — Templates:** Given an admin needs to prepare data, when they open the import screen, then they can download a blank template for each of the four sheets with correct headers.
  - **AC3 — Draft generation:** Given availability and demand, when the admin clicks Generate, then the system produces a 4-week draft assigning instructor + lane + timeslot for every class that has enrolled students, or lists it as an exception with a reason.
  - **AC4 — Ratio and lane compliance:** Given generated assignments, when validation runs, then no class exceeds its level's student-to-teacher ratio and no class is placed in an ineligible lane type.
  - **AC5 — Buffer policy:** Given a configured fill target, when the draft is generated, then classes are filled to at most the configured cap unless the admin explicitly overrides, and each override is recorded.
  - **AC6 — Role eligibility:** Given the `role_eligibility` sheet, when the draft is generated, then each operating timeslot has at least one eligible lifeguard, one deck supervisor, and one deck assistant assigned, or an explicit uncovered-role alert; staff are never assigned a role they are not flagged eligible for, and lifeguards with an expired `certification_expiry` are treated as ineligible.
  - **AC6b — Teachable levels:** Given a staff member's `teachable_levels`, when the scheduler assigns a class, then the instructor is cleared for that class's level or the class is listed as an exception.
  - **AC7 — Pairing preferences:** Given `pairing_preferences` rows, when the draft is generated, then `avoid` pairings are never assigned, `strongly_preferred` pairings are honored unless doing so would leave a class unstaffed or break a ratio/lane/certification rule, `preferred` pairings are applied as tiebreakers in `rank` order, and every unmet `strongly_preferred` pairing appears in the exceptions panel.
  - **AC7b — Continuity over time:** Given a pairing preference with a `start_date`/`end_date` range, when schedules are generated across that range, then the same instructor is retained for that student in each week where coverage allows.
  - **AC8 — Admin editability:** Given a generated draft, when an admin reassigns an instructor, moves a class, or changes a lane, then the change is saved and rules are re-validated immediately with clear warnings on violations.
  - **AC9 — Exceptions view:** Given generation completes, when the admin opens the exceptions panel, then unstaffed classes, uncovered roles, ratio/lane conflicts, and unmet `strongly_preferred` pairings are listed and grouped by timeslot.
  - **AC10 — Publish:** Given an approved draft, when the admin publishes, then the schedule is versioned and instructors can view their own assignments.
- **Non-functional criteria:**
  - **Performance:** Draft generation for a 4-week horizon across 12 lanes completes in ≤ 60 seconds.
  - **Reliability:** Generation is deterministic — identical inputs and settings produce an identical draft.
  - **Security / privacy:** Role-based access; teachers see only their own availability and assignments; only admins change global parameters or publish.
  - **Accessibility:** Schedule grid and availability forms meet WCAG 2.1 AA, including keyboard-only operation of the grid.
- **Analytics / tracking criteria:**
  - Track per cycle: generation runs, coverage %, average class utilization %, override count, manual edits per published schedule, uncovered-role count.
- **Release readiness criteria:**
  - Admin runbook and teacher availability guide published.
  - Monitoring/alerts configured for generation failures and import errors.
  - Rollback plan confirmed: revert to the previously published schedule version.

## 5) Open Questions

- **Q1:** Who is the named admin owner/decision-maker for scheduling rules?
- **Q2:** ~~Integration method~~ **Resolved:** MVP uses spreadsheet upload (`.xlsx`/`.csv`) for all four inputs. API integration deferred to a later phase.
- **Q3:** What is today's baseline for admin hours per scheduling cycle and count of unstaffed classes?
- **Q4:** Is deck supervisor/deck assistant coverage required per timeslot or per class block?
- **Q5:** Should the second lifeguard ("mostly two") be a hard requirement above a certain number of active lanes?
- **Q6:** What target date or pilot window applies to the MVP?

## Quality Gate

| Check | Status |
| --- | --- |
| Problem is specific, user-centered, evidence-backed | Pass (quantitative baselines pending) |
| Success metrics are measurable | Pass (baselines pending) |
| Scope boundaries clear | Pass |
| Acceptance criteria testable and unambiguous | Pass |
| Team can determine completion without further clarification | Partial |

**Needs clarification before development**

Missing items:
1. Named stakeholder owner (Q1)
2. Baseline metric values (Q3)
3. Role coverage granularity decision (Q4, Q5)
4. Target MVP date / pilot window (Q6)

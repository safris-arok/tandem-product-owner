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
  1. **Teacher availability entry:** Teachers enter weekly recurring availability plus exceptions/blackout dates.
  2. **Admin configuration:**
     - **Planning horizon:** 4-week rolling plan (matches monthly enrollment), regenerated weekly.
     - **Freeze window:** current week + next week locked; edits require explicit override.
     - **Buffer policy:** default fill target of **85% of level capacity** (configurable 70–100%); scheduler will not exceed the cap without an explicit admin override.
     - **Teacher–child consistency preference:** off / prefer / strongly prefer, set globally with per-student overrides.
     - **Role eligibility matrix:** per staff member flags for instructor, lifeguard, deck supervisor, deck assistant.
  3. **Generate draft:** Admin runs generation and receives a lane-by-timeslot grid with assignments plus an exceptions list.
  4. **Edit and publish:** Admin drag/drop reassigns; system re-validates rules live and blocks or warns on violations.
- **Dependencies / assumptions:**
  - Availability and enrollment data can be imported (file or API) from the existing apps.
  - Level capacity/ratio rules and lane allocation are configurable and seeded from the product context (Mini 6:1 or 3:1, Junior/Glider/Pro 4:1; lanes 1–6 half lanes for Mini/Junior, lanes 7–11 full lanes for Glider/Pro, lane 12 for adult+child).
  - Every instructor is qualified to teach any level.
- **Risks and mitigations:**
  - *Risk:* Insufficient staff for demand → *Mitigation:* clear, ranked exceptions list with the specific gap and suggested fixes.
  - *Risk:* Consistency preference blocks coverage → *Mitigation:* coverage always outranks consistency; consistency is a tiebreaker.
  - *Risk:* Import data quality issues → *Mitigation:* pre-generation validation report for missing levels, ages, or availability.

## 4) Acceptance Criteria (Definition of Done)

- **Functional criteria:**
  - **AC1 — Availability intake:** Given a teacher logs in, when they submit weekly availability and blackout dates, then it is saved and visible to admins as an input to generation.
  - **AC2 — Demand intake:** Given student enrollment data with level and requested timeslot, when it is imported, then the system reports total demand per level per timeslot and flags any unparseable records.
  - **AC3 — Draft generation:** Given availability and demand, when the admin clicks Generate, then the system produces a 4-week draft assigning instructor + lane + timeslot for every class that has enrolled students, or lists it as an exception with a reason.
  - **AC4 — Ratio and lane compliance:** Given generated assignments, when validation runs, then no class exceeds its level's student-to-teacher ratio and no class is placed in an ineligible lane type.
  - **AC5 — Buffer policy:** Given a configured fill target, when the draft is generated, then classes are filled to at most the configured cap unless the admin explicitly overrides, and each override is recorded.
  - **AC6 — Role eligibility:** Given the role eligibility matrix, when the draft is generated, then each operating timeslot has at least one eligible lifeguard, one deck supervisor, and one deck assistant assigned, or an explicit uncovered-role alert.
  - **AC7 — Consistency preference:** Given consistency is set to prefer/strongly prefer for a student, when multiple valid instructors exist, then the scheduler assigns the prior instructor where coverage is not reduced.
  - **AC8 — Admin editability:** Given a generated draft, when an admin reassigns an instructor, moves a class, or changes a lane, then the change is saved and rules are re-validated immediately with clear warnings on violations.
  - **AC9 — Exceptions view:** Given generation completes, when the admin opens the exceptions panel, then unstaffed classes, uncovered roles, and ratio/lane conflicts are listed and grouped by timeslot.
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
- **Q2:** Can we integrate via API with the existing availability and enrollment apps, or is CSV import acceptable for MVP?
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
2. Integration method for availability/enrollment data (Q2)
3. Baseline metric values (Q3)
4. Role coverage granularity decision (Q4, Q5)
5. Target MVP date / pilot window (Q6)

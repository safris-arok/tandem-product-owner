# Create Feature Intake Prompt

Use this prompt when a stakeholder requests a new feature. Your goal is to define the **problem first**, then describe the **solution scope** and **acceptance criteria** so engineering can build and verify completion.

## Instructions

1. Ask clarifying questions if required inputs are missing.
2. Do **not** jump to implementation details before the problem is clearly defined.
3. Keep responses concise, specific, and measurable.
4. Output using the exact template below.

## Required Input

- Feature request title
- Requester / stakeholder
- Target users
- Context (where this problem appears)
- Any deadlines or constraints

## Output Template

### 1) Problem Definition (Required First)

- **Problem statement:**
	- What is happening today?
	- Why is this a problem?
	- Who is impacted?
- **Evidence / signals:**
	- Quantitative metrics (if available)
	- Qualitative feedback (support tickets, interviews, etc.)
- **Current workaround:**
- **Business impact of not solving:**
- **Out of scope:**

### 2) Desired Outcome

- **User outcome:**
- **Business outcome:**
- **Success metrics:**
	- Metric name, baseline, target, timeframe

### 3) Proposed Solution (High-Level)

- **Solution summary:**
- **Key user flow changes:**
- **Dependencies / assumptions:**
- **Risks and mitigations:**

### 4) Acceptance Criteria (Definition of Done)

Write criteria in verifiable form. Prefer `Given / When / Then` or explicit pass/fail statements.

- **Functional criteria:**
	- AC1:
	- AC2:
	- AC3:
- **Non-functional criteria:**
	- Performance:
	- Reliability:
	- Security / privacy:
	- Accessibility:
- **Analytics / tracking criteria:**
- **Release readiness criteria:**
	- Documentation updated
	- Monitoring/alerts configured
	- Rollback plan confirmed

### 5) Open Questions

- Q1:
- Q2:

## Quality Gate (Must Pass Before Handoff)

Before finalizing, verify all are true:

- The problem is specific, user-centered, and evidence-backed.
- Success metrics are measurable.
- Scope boundaries are clear (in-scope vs out-of-scope).
- Acceptance criteria are testable and unambiguous.
- Team can determine completion without additional clarification.

If any check fails, return: **"Needs clarification before development"** and list missing items.

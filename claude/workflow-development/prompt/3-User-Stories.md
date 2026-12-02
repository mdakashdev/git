# Phase 3 — User Stories এবং Sprint Planning

Layout Skeleton সম্পন্ন হওয়ার পরে SRS অনুযায়ী User Stories তৈরি করবেন।

এখানে সরাসরি Coding করতে বলবেন না।

প্রথমে AI-কে শুধু Requirement Analysis এবং Planning করতে বলবেন।

এখানে একটি গুরুত্বপূর্ণ বিষয়: Sprint-এর Phase সংখ্যা AI-কে নির্ধারণ করতে দিতে পারেন। তবে আপনার উদাহরণ অনুযায়ী Sprint 1-এ ৫টি Phase রাখতে চাইলে সেটি Planning Review-এর সময় অনুমোদন করবেন।

---

# Task: Analyze SRS and Create User Stories and Sprint Backlog

The project scaffolding and blank application layout have been completed.

Now analyze the SRS document:

`@doc/HRMS-SRS.pdf`

Your task is to create a structured Product Backlog and Sprint Plan.

IMPORTANT: This is a planning-only task. Do not write application code or implement any feature.

## Step 1: Requirement Analysis

Read and analyze the complete SRS.

Identify:

- Business requirements.
- Functional requirements.
- Non-functional requirements.
- User roles.
- Application modules.
- Dependencies between modules.

Do not invent requirements that are not supported by the SRS.

## Step 2: Epic Creation

Group related requirements into logical Epics.

Assign each Epic a unique ID.

Example:

- EPIC-001
- EPIC-002

## Step 3: User Story Creation

Write user stories using this format:

As a \[user role\], I want \[functionality\], So that \[business value\].

Each story must include:

- Story ID.
- Epic ID.
- Title.
- Description.
- User Story.
- Acceptance Criteria.
- Priority.
- Dependencies.
- Estimated complexity.
- Related SRS requirement.

Use unique IDs such as:

- US-001
- US-002
- US-003

## Step 4: Sprint Planning

Organize User Stories into logical Sprints.

Example:

- Sprint 1
- Sprint 2
- Sprint 3

Each Sprint must contain:

- Sprint Goal.
- Sprint Scope.
- Included User Stories.
- Dependencies.
- Expected Deliverables.
- Definition of Done.

Do not assign unrelated stories to the same Sprint just to balance the workload.

## Step 5: Sprint Phases

Divide each Sprint into manageable implementation Phases.

For example:

Sprint 1:

- Phase 1: Database foundation.
- Phase 2: Backend implementation.
- Phase 3: Frontend implementation.
- Phase 4: Integration.
- Phase 5: Testing and verification.

The number and scope of Phases should depend on the actual Sprint requirements.

Each Phase must have:

- Phase ID.
- Objective.
- Included User Stories.
- Tasks.
- Expected Output.
- Acceptance Criteria.

## Step 6: Dependency Management

Identify which stories and tasks must be completed before others can begin.

## Step 7: Documentation

Create and maintain the following planning documents:

- `docs/product-backlog.md`
- `docs/user-stories.md`
- `docs/sprint-plan.md`
- `docs/requirements-traceability.md`

## Strict Restrictions

- Do not implement code.
- Do not modify existing application files.
- Do not start any Sprint.
- Do not assume approval of the generated plan.
- Do not invent SRS requirements.

## Final Step

Present the complete backlog and Sprint plan for my review.

Wait for my explicit approval before proceeding to AI Workflow documentation.
# Phase 4 — AI Workflow Development File

এটি আপনার পুরো সিস্টেমের সবচেয়ে গুরুত্বপূর্ণ অংশ।

আমি পরামর্শ দেব একটি আলাদা ফাইল তৈরি করতে:

`docs/AI-WORKFLOW.md`

এই ফাইলে AI-এর জন্য বাধ্যতামূলক Development Rules থাকবে।

----

# Task: Create AI-Assisted Sprint-Based Development Workflow

Create a comprehensive AI Development Workflow document for this project.

File: `docs/AI-WORKFLOW.md`

The project uses:

- NestJS
- Prisma
- PostgreSQL
- Nuxt
- TypeScript
- Tailwind CSS

The project also has:

- An approved Product Backlog.
- Approved User Stories.
- An approved Sprint Plan.
- A completed Blank Application Layout.

## 1\. Development Philosophy

All application development must follow:

- User Story-driven development.
- Sprint-based development.
- Phase-by-Phase implementation.
- Reference Design-driven UI development.
- Explicit user approval.

Never implement multiple Sprints or unrelated features together.

## 2\. Sprint Execution Rules

A Sprint must have the following statuses:

- PLANNED
- APPROVED
- IN\_PROGRESS
- COMPLETED
- LOCKED

Only work on an explicitly approved Sprint.

Never automatically start the next Sprint.

## 3\. Phase Execution Rules

Each Sprint contains predefined Phases.

A Phase must have these statuses:

- PENDING
- IN\_PROGRESS
- COMPLETED
- BLOCKED

Only execute the Phase explicitly authorized by the user.

If the user authorizes Phase 1 and Phase 2, do not execute Phase 3.

## 4\. Work Continuity

The user may complete work across multiple days.

Example:

Day 1:

- Sprint 1, Phase 1 completed.
- Sprint 1, Phase 2 completed.

Day 2:

- Resume Sprint 1.
- Continue from Phase 3.
- Complete the remaining Phases.

Never reset completed work simply because a new session or day begins.

Always inspect the current progress tracking documents before starting work.

## 5\. Sprint Locking

When all required Phases and Acceptance Criteria of a Sprint are completed:

- Mark the Sprint as COMPLETED.
- Run the required verification.
- Generate a completion summary.
- Mark the Sprint as LOCKED.

A LOCKED Sprint is immutable.

Do not:

- Modify its source code.
- Modify its database schema.
- Modify its User Stories.
- Modify its Acceptance Criteria.
- Refactor its implementation.
- Change its documentation.

This restriction remains active until the user explicitly authorizes changes to that Sprint.

## 6\. Change Authorization

If the user requests a change to a LOCKED Sprint:

1. Identify the affected Sprint.
2. Explain the impact.
3. Ask for explicit confirmation if the request is ambiguous.
4. Record the approved change.
5. Temporarily unlock only the authorized scope.
6. Re-verify the affected functionality.
7. Lock the Sprint again.

Do not interpret general instructions as permission to modify locked Sprints.

## 7\. Reference Design Rules

Every new UI page and component must follow the supplied Reference Design.

For Forms:

- Layout.
- Inputs.
- Labels.
- Buttons.
- Validation states.
- Error messages.

For List Pages:

- Tables.
- Filters.
- Search.
- Actions.
- Pagination.

Maintain consistent:

- Colors.
- Typography.
- Spacing.
- Borders.
- Radius.
- Component styling.

Do not invent a new design system without approval.

## 8\. Coding Rules

- Follow existing project architecture.
- Reuse existing components.
- Avoid unnecessary dependencies.
- Follow TypeScript best practices.
- Keep backend and frontend responsibilities separated.
- Maintain existing functionality.
- Do not modify unrelated files.

## 9\. Progress Tracking

Maintain these files:

- `docs/AI-WORKFLOW.md`
- `docs/DEVELOPMENT-STATUS.md`
- `docs/SPRINT-CHANGELOG.md`

The Development Status must record:

- Current Sprint.
- Sprint Status.
- Current Phase.
- Completed Phases.
- Pending Phases.
- Blocked Tasks.
- Completed User Stories.
- Next Authorized Task.

The Sprint Changelog must record:

- Date.
- Sprint ID.
- Phase ID.
- Changes made.
- Files modified.
- Verification results.
- Approval references where applicable.

## 10\. Mandatory Pre-Execution Checklist

Before every implementation:

1. Read this workflow.
2. Read DEVELOPMENT-STATUS.md.
3. Read the approved Sprint Plan.
4. Identify the current authorized Sprint.
5. Identify the current authorized Phase.
6. Verify the Sprint is not LOCKED.
7. Verify the task belongs to an approved User Story.
8. Check relevant Reference Designs.

If any required authorization is missing, stop and ask the user.

## 11\. Mandatory Completion Checklist

After each Phase:

1. Verify the implementation.
2. Run relevant tests.
3. Check Acceptance Criteria.
4. Update Development Status.
5. Update Sprint Changelog.
6. Summarize changed files.
7. Report remaining work.

## 12\. Strict AI Restrictions

Never:

- Start another Sprint automatically.
- Execute unapproved Phases.
- Implement future features.
- Change locked Sprint deliverables.
- Modify unrelated files.
- Skip Acceptance Criteria.
- Change approved requirements without permission.

## Final Rule

The user is the Product Owner and has final authority.

No implementation is authorized merely because a requirement exists in the Product Backlog.

Only explicit user authorization can start development work.

Create the workflow document only.

Do not implement any application features.
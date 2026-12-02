# ৬. Phase 5 — CLAUDE.md তৈরি

এখানে একটি গুরুত্বপূর্ণ পার্থক্য বুঝতে হবে।

- `CLAUDE.md` = Claude-এর জন্য Project Instruction এবং Entry Point।
- `AI-WORKFLOW.md` = কীভাবে Development করতে হবে তার বিস্তারিত নিয়ম।
- `DEVELOPMENT-STATUS.md` = বর্তমানে কোন Sprint ও Phase-এর কাজ চলছে।
- `SPRINT-CHANGELOG.md` = কী কী পরিবর্তন হয়েছে তার ইতিহাস।

অর্থাৎ, সবকিছু `CLAUDE.md`-তে রাখার প্রয়োজন নেই।

---

# Task: Create CLAUDE.md Project Instructions

Create a root-level `CLAUDE.md` file for this project.

The purpose of this file is to provide Claude Code with the essential project context and mandatory development instructions.

## Project Context

Technology Stack:

Backend:

- NestJS
- TypeScript
- Prisma

Frontend:

- Nuxt
- TypeScript
- Tailwind CSS

Database:

- PostgreSQL

## Required Documentation References

Claude must read and follow these documents before implementation:

1. `docs/AI-WORKFLOW.md`
2. `docs/DEVELOPMENT-STATUS.md`
3. `docs/SPRINT-CHANGELOG.md`
4. `docs/product-backlog.md`
5. `docs/user-stories.md`
6. `docs/sprint-plan.md`

## Mandatory Rules

### 1\. Sprint-Based Development

- Never start a Sprint automatically.
- Never implement an unapproved Sprint.
- Work only on explicitly authorized User Stories and Phases.

### 2\. Phase-Based Execution

- Execute only the authorized Phase.
- Do not continue to the next Phase without authorization.
- Maintain progress across sessions.

### 3\. Sprint Locking

- A LOCKED Sprint must never be modified without explicit user authorization.
- Never refactor or change completed Sprint deliverables without permission.

### 4\. Reference Design

- Follow the provided Reference Designs.
- Maintain consistent UI styling.
- Reuse existing components.
- Do not invent a new design system.

### 5\. Scope Control

- Do not implement future features.
- Do not modify unrelated files.
- Do not introduce unnecessary dependencies.
- Do not change approved requirements without permission.

### 6\. Documentation

After each authorized Phase:

- Update DEVELOPMENT-STATUS.md.
- Update SPRINT-CHANGELOG.md.
- Report completed User Stories.
- Report verification results.

## Before Every Task

Always verify:

- Current Sprint.
- Current Phase.
- Sprint status.
- Phase status.
- User authorization.
- Relevant Acceptance Criteria.

If the request conflicts with the workflow, stop and ask for clarification.

## Priority of Instructions

Follow this priority:

1. Explicit user instructions for the current task.
2. Sprint and Phase authorization rules.
3. `docs/AI-WORKFLOW.md`.
4. Approved User Stories and Sprint Plan.
5. Existing project architecture and coding conventions.

An explicit user request to modify a locked Sprint must be scoped and recorded before implementation.

## Final Instruction

Claude must act as a controlled, Sprint-based development assistant.

Never assume permission to implement more than the user explicitly requested.

Do not implement any feature while creating this file.
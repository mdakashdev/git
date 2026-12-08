# 1. make product backlog

# Task: Create Master Product Backlog

Analyze the complete SRS document:

`docs/HRMS-SRS.pdf`

Create only one file:

`docs/product-backlog.md`

The purpose is to create a high-level product roadmap based entirely on the SRS.

## Required Contents

### 1. Product Overview
A brief overview of the product and its objectives.

### 2. User Roles
List all user roles identified in the SRS.

### 3. Application Modules
List all application modules / sidebar sections and their related features.

### 4. Sprint Breakdown
Divide all SRS features into logical development Sprints.

For each Sprint, include only:

- Sprint ID and Name.
- Sprint Goal.
- Related SRS Sections / Requirements.
- Application Modules and Features included.
- Number of Implementation Phases.
- Phase names and their brief scope.

Organize features according to their dependencies and logical implementation order.

Clearly distinguish MVP features (SRS Section 3) from Full Version features (SRS Section 4).

## Rules

- Use the SRS as the single source of truth.
- Do not invent requirements, modules or user roles.
- Do not create detailed User Stories yet.
- Do not create separate Sprint plan files.
- Do not create a stories folder.
- Do not modify any existing application files.
- Do not write or implement code.
- Do not start any Sprint.
- Keep the document concise and easy to understand.

## Final Step

Present the proposed product structure, user roles, total number of Sprints and Sprint breakdown for my review.

Stop and wait for my explicit approval before creating any further planning documents.

---



# 2. making user stories , sprint based

# Task: Create Sprint User Stories

Read the following documents:

- `docs/product-backlog.md`
- `docs/HRMS-SRS.pdf`

Create detailed User Stories for **Sprint 1,2 only**.

## Story Organization

Create a `stories/sprint-[SPRINT_NUMBER]/` directory.

Organize stories by application module or feature.

For example:

- `stories/sprint-1/01-module-name.md`
- `stories/sprint-1/02-module-name.md`
- `stories/sprint-1/03-module-name.md`

## Story Format

Follow the structure and level of detail of the provided Bills User Stories example.

Each module/feature document must contain:

1. Module / Feature title.
2. Brief description and related SRS requirement.
3. Shared business rules applicable to its stories.
4. Individual User Stories using sequential IDs.

Each User Story must include:

- Story ID and Title.
- Priority and SRS Traceability.
- User Story: As a [role], I want [functionality], so that [business value].
- Detailed scenarios using Given / When / Then.

Acceptance Criteria must describe actual expected application behaviour, including relevant:

- UI sections, labels and actions.
- Business rules and validations.
- Success and error scenarios.
- Empty states and edge cases.
- Permissions and role restrictions.
- Relevant data behaviour.

Include only requirements supported by the SRS.

## Rules

- Follow the approved Master Product Backlog for Sprint scope.
- Use the SRS as the source of truth for business rules and expected behaviour.
- Do not invent features, business rules, UI behaviour or permissions.
- Preserve exact terminology from the SRS.
- Keep stories logically grouped by module and feature.
- Avoid duplicate or overlapping stories.
- Identify unclear requirements instead of making assumptions.
- Do not write application code or implement anything.
- Do not start the Sprint.

## Final Review

After creating the stories:

1. Present the list of generated story files.
2. Summarize the stories created.
3. Highlight unclear requirements and open questions.
4. Wait for my explicit approval before proceeding to Sprint implementation planning.


---


## User Story ID & Header Convention

Use **Module-based User Story IDs**, NOT Sprint-based IDs.

### 1. ID Format

Follow this exact format:

`US-[MODULE_CODE]-[SEQUENTIAL_NUMBER]`

Examples:
- `US-PE-001`
- `US-PE-002`
- `US-AA-001`
- `US-EM-001`

### 2. Module Code

- Assign a short, meaningful, unique code to each application module or feature group.
- Derive the code from the module name.
- Keep the same code consistent across all sprints.
- Do not use Sprint numbers in User Story IDs.
- Do not reuse an ID for another story.
- Sequential numbering must continue across sprints for the same module.

Example:

**Platform Environment & CI**
- US-PE-001
- US-PE-002
- US-PE-003

If the same module has additional stories in Sprint 2, continue:
- US-PE-004
- US-PE-005

### 3. Story Header Format

Use this exact Markdown structure for every User Story:

`### US-PE-001 — Run the entire system locally with Docker Compose`

`- **Priority:** P1 | **Traces to:** RS-01`

Replace the ID, title, priority and SRS references with the actual values applicable to each story.

### 4. Priority Convention

Use the following priority labels:

- P1 — Highest priority
- P2 — Medium priority
- P3 — Lower priority

Determine priority based on the approved Master Product Backlog. Do not assign priorities based on assumptions.

### 5. SRS Traceability

- Use the exact requirement IDs from the SRS whenever available.
- Preserve the original SRS section references when requirement IDs are unavailable.
- Multiple references may be separated by commas.
- Never invent requirement IDs or traceability references.

### 6. Formatting Rules

- Do not use a Markdown table for Priority and SRS Traceability.
- Keep Priority and Traces to on a single line.
- Preserve the existing detailed User Story and Given / When / Then Acceptance Criteria structure.
- Apply this convention consistently to every User Story in Sprint 1 and Sprint 2.





# 3. making claude.md file

# Task: Create / Update CLAUDE.md

Read the following project files before creating the document:

- `docs/HRMS-SRS.pdf`
- `docs/product-backlog.md`
- `stories/` (all existing Sprint user stories)
- Existing project structure and relevant `CLAUDE.md` files, if available.

Create or update the root `CLAUDE.md` using the exact structure, formatting style, and level of detail of my provided HRMS `CLAUDE.md` example.

## Required Structure

Follow this exact section order:

1. Project title and overview
2. Source of truth
3. Sprint scope and breakdown
4. User story organization and ID convention
5. Sprint plan file convention
6. Project directory structure
7. `## Sprints (none yet) are locked`
    - Locked Sprint records (when applicable)
    - Locked Sprint protection rules
8. `## Current Sprint`
    - Current Sprint number and name
    - Overall status
    - Plan file reference
    - Project-level open issues
9. `## How we work`
    - Commands table
    - Sprint plan file rules
    - Status legend
    - Decisions and open questions
    - Workflow
    - Sprint completion and locking rules
    - Locked-file exception rules
    - Sync rules
    - Golden rule

## Important Requirements

- Match my example's Markdown formatting, headings, tables, lists, blockquotes, and HTML comments where applicable.
- Keep the document concise but complete.
- Use actual project information from the repository. Never invent SRS requirements, Sprint scope, stories, decisions, statuses, file paths, commit hashes, or tags.
- Determine the total number of Sprints and MVP / Full Version breakdown from `docs/product-backlog.md`.
- Determine the current Sprint and its actual status from existing project records.
- If no Sprint has been approved and locked, explicitly state that no Sprint is locked yet.
- Detailed step-by-step progress, decisions, open questions, and verification results belong only in `sprint-[N]-plan.md`, not in `CLAUDE.md`.
- `CLAUDE.md` must maintain project-wide rules, overall Sprint status, locked Sprint records, and references to Sprint plan files.
- Preserve existing valid project decisions and rules. Do not overwrite or discard them without justification.
- Do not create Sprint plans, user stories, code, or implementation files as part of this task.

## Output

Create the root `CLAUDE.md` file.

After creating it, report:
- What was documented.
- Which source files were reviewed.
- Any information that could not be verified.

Do not start any Sprint or implementation work.


---





# Phase 3 — User Stories এবং Sprint Planning

Layout Skeleton সম্পন্ন হওয়ার পরে SRS অনুযায়ী User Stories তৈরি করবেন।

এখানে সরাসরি Coding করতে বলবেন না।

প্রথমে AI-কে শুধু `Requirement Analysis এবং Planning` করতে বলবেন।

গুরুত্বপূর্ণ বিষয়: 
- Sprint-এর Phase সংখ্যা AI-কে নির্ধারণ করতে দিতে পারেন।
- Sprint 1-এ ৫টি Phase রাখতে চাইলে সেটি Planning Review-এর সময় অনুমোদন করবেন।

Target - SRS / HTML file dekhe/theke - stories likhbo : srs dekhe sprint a vag kore stories likhbe. 

> jehetu amar srs ache tahole to aar requriment analysis, planning & other thing need nai. 


- sprint backlog na kore, product backlog kori?
---

ami khub simple vabe caitechi. 

amar srs a everything ache, so amar first need sprint plan - 

amar srs theke koita sprint hobe tar Sprint Plan. and koita product er section / Application modules hobe and prduct er User roles gulo ki

ei jonno akta master file like product-backlog.md file thakte pare.


then akta stories folder korbe then sekhane - 

like srs a, system feature (mvp) 3.1 theke 3.6 pojjonto feature ache. system feature (full version) a 4.1 theke 4.7, ei feuter gule ke sprint a vag 
kore then stories like that. 





---

aar sei sprint er jonno akta sprint-plan file create hobe, Decisions so far section ta amar jokhon kaj korbo seita question kore amra jei decison 
nibo seita akta akta kore add hobe.

like -


claude.md file a 3 ta section must - 

1. sprint 1,2, are locked 
2. Rules 
3. current sprint 

# CLAUDE.md

Rules:
1. **Do not change Sprint 1, 2, 3 or 4 unless the user explicitly asks for that specific change.** This includes code, stories, migrations, seeders, tests and docs that belong to a locked sprint.
2. **If a change to a locked sprint looks necessary** (a bug, a conflict with Sprint 5 work, a refactor or a shared helper), stop and ask the user first. Explain what you would change, where, and why, then wait for approval. Don't make the change as a side effect of Sprint 5 work.
3. **Approval covers only the change that was approved.** It doesn't unlock the rest of the locked sprints.
4. **Never edit an existing migration.** Schema or data changes go in a new migration, and only when it's Sprint 5 work or an approved change to a locked sprint.
5. Sprint 5 work goes in new files where possible. If Sprint 5 needs to extend a locked file (for example a new route, a new nav item or a new field on a shared type), that counts as a change to a locked sprint: ask first.
6. To see whether a file is locked, run `git diff sprint-4 -- <path>` or `git log sprint-4 -- <path>` (use `sprint-1`, `sprint-2` or `sprint-3` to tell the sprints apart).



---

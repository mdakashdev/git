# Summary 

Target - sprint based stories likha , making user stories.

then jei module / feature hobe sei gulo storeis formate thakbe

---

# Task: Create Sprint User Stories

Read the following documents:

- `docs/backlog/product-backlog.md`
- `docs/HRMS-SRS.pdf`

Create detailed User Stories for **Sprint 1 and Sprint 2 only**.

Use the approved Master Product Backlog to determine Sprint scope and the SRS as the source of truth for detailed requirements.

---

## 1. Story Organization

Create the following directories:

- `docs/stories/sprint-1/`
- `docs/stories/sprint-2/`

Organize stories by application module or feature.

Each module/feature should have a separate Markdown file.

For example:

- `docs/stories/sprint-1/01-module-name.md`
- `docs/stories/sprint-1/02-module-name.md`
- `docs/stories/sprint-1/03-module-name.md`
- `docs/stories/sprint-2/01-module-name.md`
- `docs/stories/sprint-2/02-module-name.md`

Use sequential file numbering within each Sprint directory.

---

## 2. User Story ID & Header Convention

Use **Module-based User Story IDs**, NOT Sprint-based IDs.

### 2.1. ID Format

Follow this exact format:

`US-[MODULE_CODE]-[SEQUENTIAL_NUMBER]`

Examples:

- `US-PE-001`
- `US-PE-002`
- `US-AA-001`
- `US-EM-001`

### 2.2. Module Code

- Assign a short, meaningful, unique code to each application module or feature group.
- Derive the code from the actual module or feature name.
- Keep the same code consistent across all Sprints.
- Do not use Sprint numbers in User Story IDs.
- Do not reuse an ID for another story.
- Sequential numbering must continue across Sprints for the same module.

Example:

**Platform Environment & CI**

Sprint 1:
- US-PE-001
- US-PE-002
- US-PE-003

Sprint 2:
- US-PE-004
- US-PE-005

Before creating new IDs, check the existing story files to avoid duplicate IDs.

### 2.3. Story Header Format

Use this exact Markdown structure for every User Story:

`### US-PE-001 — Run the entire system locally with Docker Compose`

`- **Priority:** P1 | **Traces to:** RS-01`

Replace the example ID, title, priority and SRS references with the actual values applicable to each story.

### 2.4. Priority Convention

Use the following priority labels:

- P1 — Highest priority
- P2 — Medium priority
- P3 — Lower priority

Determine priorities based on the approved Master Product Backlog. Do not assign priorities based on assumptions.

### 2.5. SRS Traceability

- Use exact requirement IDs from the SRS whenever available.
- Preserve original SRS section references when requirement IDs are unavailable.
- Multiple references may be separated by commas.
- Never invent requirement IDs or traceability references.
- Ensure every User Story has appropriate SRS traceability.

### 2.6. Formatting Rules

- Do not use a Markdown table for Priority and SRS Traceability.
- Keep Priority and Traces to on a single line.
- Apply this convention consistently to every User Story in Sprint 1 and Sprint 2.

---

## 3. Story Document Format

Follow the structure and level of detail of the provided Bills User Stories example.

Each module/feature document must contain:

1. Module / Feature title.
2. Brief description and related SRS requirements.
3. Shared business rules applicable to its stories.
4. Individual User Stories using module-based sequential IDs.

Each User Story must include:

- Story ID and Title.
- Priority and SRS Traceability.
- User Story: As a [role], I want [functionality], so that [business value].
- Detailed Acceptance Criteria using Given / When / Then scenarios.

### Acceptance Criteria Requirements

Acceptance Criteria must describe actual expected application behaviour, including relevant:

- UI sections, labels and actions.
- Business rules and validations.
- Success and error scenarios.
- Empty states and edge cases.
- Permissions and role restrictions.
- Relevant data behaviour.
- Data creation, updates, retrieval and deletion where supported by the SRS.
- Relevant status changes and workflow behaviour where defined in the SRS.

Use multiple detailed scenarios where necessary to cover the complete expected behaviour.

Do not write vague or generic acceptance criteria.

Each scenario must be testable and describe a specific expected application behaviour.

---

## 4. Rules & Constraints

### Scope Control

- Follow the approved Master Product Backlog for Sprint scope.
- Create User Stories for Sprint 1 and Sprint 2 only.
- Do not include features belonging to other Sprints.
- Do not add new features or change the approved Sprint breakdown.

### Requirement Accuracy

- Use the SRS as the single source of truth for business rules and expected behaviour.
- Do not invent features, business rules, UI behaviour, validations or permissions.
- Preserve exact terminology from the SRS.
- Do not assume missing business rules or application behaviour.
- Identify unclear or incomplete requirements instead of making assumptions.
- If a requirement is ambiguous, document the ambiguity and leave the affected behaviour unresolved.

### Story Quality

- Keep stories logically grouped by module and feature.
- Avoid duplicate or overlapping stories.
- Ensure each story represents a meaningful, independently understandable requirement.
- Do not unnecessarily split a single requirement into multiple overlapping stories.
- Do not combine unrelated requirements into one story.
- Ensure acceptance criteria are specific, measurable and testable.
- Do not add technical implementation details unless explicitly required by the SRS.

### Project Safety

- Do not write application code.
- Do not implement anything.
- Do not modify existing application files.
- Do not create Sprint implementation plans.
- Do not start any Sprint.
- Only create the requested User Story documents inside the `stories/` directory.

---

## 5. Final Review

After creating all User Story documents for Sprint 1 and Sprint 2:

### 5.1. Generated Files

Present the complete list of generated story files, grouped by Sprint.

### 5.2. Story Summary

Summarize:

- Modules/features covered in each Sprint.
- Total User Stories created per Sprint.
- Total User Stories created across both Sprints.
- Story ID ranges for each module.

### 5.3. Unclear Requirements & Open Questions

Highlight:

- Ambiguous SRS requirements.
- Missing business rules.
- Unclear UI behaviour.
- Unspecified validations or permissions.
- Conflicting or incomplete requirements.
- Any requirement that needs clarification before implementation.

Do not resolve these issues using assumptions.

### 5.4. Final Approval

Present the completed User Story documents and review summary.

**Stop and wait for my explicit approval before creating any Sprint implementation plan or proceeding with Sprint execution.**

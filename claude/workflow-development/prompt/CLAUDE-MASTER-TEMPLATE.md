
# CLAUDE.md Master Template

## Mandatory Structure

Every root `CLAUDE.md` must follow this exact structure:

# [Project Title]

## Source of truth

- `[Primary source file path]` (Version, Date)

## Sprint scope

- `docs/backlog/product-backlog.md` ([Total Sprints] Sprints — MVP: Sprints [MVP Start]–[MVP End], Full Version: Sprints [Full Start]–[Full End])

## User story organization and ID convention

- **Location:** `docs/stories/sprint-[N]/`
- **IDs:** `US-[MODULE_CODE]-[NNN]` (unique, sequential per module, never reused).
- **Story format:** Follow the established User Story format.
- **Open questions:** Follow the project's established OQ ID convention.
- **Existing stories and used IDs:** Check `docs/stories/` before creating new stories. Never reuse existing IDs.

## Sprint plan file convention

- `docs/plan/sprint-[N]-plan.md`
- One file per Sprint. The plan is the single source of truth for its Sprint's tasks, progress, decisions and verification results.

## Sprints (none yet) are locked

_No Sprint has been approved and locked yet._

<!-- Locked Sprint record template — add one per locked Sprint:
### Sprint N — Name — LOCKED
- **Locked on:** YYYY-MM-DD · **Commit:** `<hash>` · **Tag:** `<tag or none>`
- **Plan file:** `docs/plan/sprint-N-plan.md`
- **Scope / files:** …
- **Approved exceptions:** none
-->

### Locked Sprint records

### Locked Sprint protection rules

1. Never modify a locked Sprint without the user's explicit permission for that specific change.
2. Never edit, delete, rename, move, refactor or rewrite files that belong to a locked Sprint, including its plan file and stories.
3. Never make indirect changes that affect locked Sprint functionality or previously approved work.
4. Never modify an existing migration file. Add a new migration instead.
5. If current Sprint work requires changing a locked Sprint file, stop immediately.
6. Explain exactly which file needs to change and why.
7. Wait for explicit approval before making that specific change.
8. Approval for one change does not unlock the entire Sprint.
9. Without approval, leave all locked Sprint files unchanged.
10. Before modifying an existing file, check its Git history when needed to see whether it belongs to a locked Sprint.

## Current Sprint

### Current Sprint number and name

[Current Sprint Number] — [Sprint Name] ([Release])

### Overall status

[Current Sprint Status]

### Plan file reference

`docs/plan/sprint-[N]-plan.md`

### Project-level open issues

- **[Open Question ID]:** [Short issue description]

## How we work

### Commands

| Command | Meaning |
|---|---|
| `go sprint-N` | If no plan exists, read the required project files, create the Sprint plan and stop for approval. If a plan exists, resume as `continue`. |
| `go sprint-N step X` | Execute only step X, then stop for approval. |
| `go sprint-N step X-Y` | Execute steps X to Y in order. Never go beyond Y. |
| `go sprint-N continue` | Read the plan and resume at the first step that is not ✅. Never repeat completed work. |

### Sprint plan file rules

- Each Sprint must have one plan file: `docs/plan/sprint-[N]-plan.md`.
- The Sprint plan is the single source of truth for its tasks, progress, decisions and verification results. Do not duplicate these details in `CLAUDE.md`.
- Always read the existing plan before starting or continuing a Sprint.
- Update the plan after each step and whenever progress, decisions or open questions change. Never repeat completed steps.

### Status legend

⬜ Pending · 🔵 Running · 🟡 In Progress · 🟠 Awaiting approval · ✅ Done (user-approved)

- 🔵 when a step starts → 🟡 while actively working → 🟠 when work and verification are complete → ✅ only after explicit user approval.

### Decisions and open questions

### Workflow

1. Never implement before the Sprint plan has been created and approved.
2. Work one step at a time, in order. Do only what the user explicitly asks.
3. After each step, report completed work, changed files, verification results and current progress. Then stop and wait for approval.

### Sprint completion and locking

### Locked-file exceptions

### Sync

### Golden rule

## Rules

The following rules apply only when generating or updating the root `CLAUDE.md`.
Do not include this `## Rules` section in the generated root `CLAUDE.md`.

- Preserve every heading exactly as written.
- Never rename, rephrase, add, remove, or reorder any section or subsection.
- Preserve the exact capitalization, wording, and heading hierarchy.
- Project-specific content may change, but the structure must remain identical.
- If information is unavailable, keep the heading and write `Not yet documented` or `Could not be verified`.
- Never invent project information.
- Before saving, verify every heading against this template.
- Keep the Source of truth section minimal. Include only the primary source file path, version, and date as a bullet point. Do not add explanations, descriptions, or additional source categories.
- Determine the total number of Sprints and MVP / Full Version Sprint ranges dynamically from the project's product backlog. Never use hardcoded Sprint numbers or ranges from this template.
- Follow the exact content format defined for each section in this Master Template. Do not add extra descriptions, explanations, or project-specific details unless explicitly specified.
- Always preserve all 10 Locked Sprint protection rules exactly as written, including their wording, numbering and order. Never omit, summarize or modify them.
- Preserve the Locked Sprint record template exactly as written. Add a locked Sprint record only when an actual Sprint has been explicitly approved and locked by the user.
- Determine the current Sprint, name, release and status from existing project records. Never hardcode Sprint-specific information.
- List only actual unresolved project-level open issues with their existing IDs and concise descriptions.
- Do not invent open questions or duplicate detailed explanations from Sprint plan files.
- If no current Sprint exists, write `Not yet started`.
- If no project-level open issues exist, write `None`.
- Keep this section in the exact format defined by the template.
- Never replace fixed rules or templates with shorter summaries. Preserve their complete content exactly as written.
- Always preserve the heading `## Sprints (none yet) are locked` exactly as written, even after Sprints are locked. Update only the status text and Locked Sprint records.

**Golden Rule:** Content may change, but the structure must never change.

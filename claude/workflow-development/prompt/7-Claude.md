# Summary 

my target claude md file banano 

ja diye ami cai, eikhane track ki ki rakhbo. 

application ta ki tar describe one line a.





sekhane nicher section gulo thakbe

1. lock sprint (jei sprint gulo hoye jabe seigulo lock hobe change hobe na like sprint 1,2, are locked)
2. Rules
3. current sprint
4. project-level open question
5. how we work
   mane ami jokhon command dibo `go sprint-1` then sei akta sprint-1-plan create korbe
    - Decision and open question
    - Workflow


so, sprint plan create korar jonno akta section thakbe. 


> akta prompt er structue always same asar jonno akta master template lagbe, ja always seita follow korbe 

> template korar somay mathai rakte hobe, sorboccho dynamic hoccke kina.

Example : project docs/template/CLAUDE-MASTER-TEMPLATE.md ei name a akta file korbo then sekhane formate ta rakhbo.


## Result / Output 

- application ta ki tar summary
- Source of truth 
- Sprint scope and breakdown
- User story organization and ID convention
- Sprint plan file convention
- Project directory structure
- Sprints (none yet) are locked
  - Locked Sprint protection rules
- Current Sprint
  - Project-level open issues
- How we work
  - Commands
  - Sprint plan file rules
  - Status legend
  - Decisions and open questions
  - Workflow
  - Sprint completion and locking
  - Locked-file exceptions
  - Sync
  - Golden rule

Sprint scope and breakdown ta ki ato big dorkar ache, because already to backlog/product-backlog.md file sob breakdown 
ache, tahole abar cluade.md file redundency i think need nai.



---

# Task: Create / Update CLAUDE.md

Read the following project files before creating the document:

- `docs/HRMS-SRS.pdf`
- `docs/backlog/product-backlog.md`
- `docs/stories/` (all existing Sprint user stories)
- Existing project structure and relevant `CLAUDE.md` files, if available.

Create or update the root CLAUDE.md file

## Master Template (Mandatory)

Read and strictly follow `docs/template/CLAUDE-MASTER-TEMPLATE.md` when creating or updating the root `CLAUDE.md`.

The Master Template defines the exact headings, section order, formatting, and hierarchy.

- Do not rename, rephrase, add, remove, merge, split, or reorder any section or subsection.
- Preserve the exact wording, capitalization, and heading hierarchy.
- Project-specific content may vary, but the document structure must remain identical.
- Before saving, verify the completed `CLAUDE.md` against the Master Template.

## Important Requirements

- Follow consistent Markdown formatting for headings, tables, lists, blockquotes, and HTML comments where applicable.
- Keep the document concise but complete.
- Use actual project information from the repository. Never invent SRS requirements, Sprint scope, stories, decisions, statuses, file paths, commit hashes, or tags.
- Determine the total number of Sprints and MVP / Full Version breakdown from `docs/backlog/product-backlog.md`.
- Determine the current Sprint and its actual status from existing project records.
- If no Sprint has been approved and locked, explicitly state that no Sprint is locked yet.
- Detailed step-by-step progress, decisions, open questions, and verification results belong only in `docs/plan/sprint-[N]-plan.md`, not in `CLAUDE.md`.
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


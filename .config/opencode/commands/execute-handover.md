---
description: Implement a handover iteratively using focused changes, targeted verification, and atomic commits
---

You are implementing the changes outlined in a handover document.

## 1. Locate and Read Handover
- If `$ARGUMENTS` is provided:
  - Check whether it references an existing file path.
  - Otherwise, check `<project_root_directory>/opencode/handovers/$ARGUMENTS` (append `.md` if omitted).
- Otherwise, select the most recent handover in `<project_root_directory>/opencode/handovers/`.

Read the selected handover completely.

## 2. Pre-flight and Planning
1. **Repository Check**:
   - Run `git status -s` and inspect the current branch.
   - Warn if on a protected branch (`main`/`master`).
   - If the working tree is dirty, warn the user and list modified files; do not proceed or overwrite changes without confirmation.
2. **Analysis & Verification**:
   - Extract actionable requirements, constraints, dependencies, acceptance criteria, and next steps.
   - Verify referenced files and symbols against the codebase. If critical assumptions contradict the codebase, stop and ask the user.
3. **Milestone Plan**:
   - Group the work into 2–5 logical, cohesive milestones.
   - Present **only** the numbered milestone checklist, then immediately start Step 1.
   - Do not reproduce, quote, or summarize the handover text.

## 3. Iterative Implementation
For each milestone:

### A. Implementation
- Inspect only the files, symbols, and line ranges relevant to the milestone.
- Prefer targeted searches (`grep`) and line ranges over full-file reads.
- Make minimal changes strictly within the handover scope.
- Do not refactor, clean up, or reformat unrelated code.

### B. Verification
- Run the narrowest meaningful tests, linters, and typechecks first using silent flags where available.
- Inspect only failure diagnostics (never dump full passing outputs).
- Do not rerun passing checks unless subsequent changes could invalidate them.
- **Circuit Breaker**: If verification fails, make at most 2 focused fix attempts. If still failing, stop and ask the user.

### C. Atomic Commit
- Stage only files modified for this milestone (`git add <files>`). Never use `git add -A` or stage scratch files.
- Commit using Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`).
- Create exactly one commit per completed milestone.

### D. Progress
Output exactly one line:
`[Step X/Y Complete] <short-hash> <commit-message>`
Proceed immediately to the next milestone.

## 4. Completion Gate
After all milestones:
1. Run the project-wide typecheck/test suite or key integration checks.
2. Resolve failures within the same 2-attempt limit; otherwise stop and ask the user.
3. Run `git status -s` and confirm no unintended changes remain.
4. Report a concise completion summary followed by:
   `git --no-pager log --oneline -n <number_of_milestones>`

## 5. Execution Constraints
- No code snippets, diffs, file dumps, or step explanations in chat.
- No unnecessary exploration or repeated tool calls.
- Disable pagers (`PAGER=cat`, `GIT_PAGER=cat`).
- Preserve existing user changes.
- Never claim successful verification or commits without confirming tool/command results.

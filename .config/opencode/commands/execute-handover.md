---
description: Implement handover iteratively with minimal tokens and atomic commits
---

Execute changes from a handover document with strict token conservation.

## 1. Locate Handover
- If `$ARGUMENTS` is given: check as file path, or in `opencode/handovers/$ARGUMENTS(.md)`.
- Otherwise: take the newest file in `opencode/handovers/`.
- Read only relevant sections (requirements, target files, next steps). Skip background narratives.

## 2. Pre-flight & Plan
1. Check `git status -s`. Stop if working tree is dirty or on `main`/`master`.
2. Verify target files/symbols exist using quick `grep`/`read` with narrow offsets.
3. Break into 2–4 cohesive milestones.
4. Output **only** the numbered milestone checklist, then immediately start Milestone 1. Do not summarize or quote the handover.

## 3. Milestone Execution Loop
For each milestone:
1. **Targeted Edit**: Read only necessary line ranges (never full files unless <80 lines). Make strictly required edits; no style cleanup or refactoring outside scope.
2. **Minimal Verification**: Run targeted unit test/typecheck with quiet flags (`-q`, `--silent`). If failing, inspect only the error stack (pipe/filter out passing noise). Max 2 fix attempts before stopping.
3. **Commit**: `git add <specific-files>` and commit with Conventional Commits format (`feat:`, `fix:`, etc.).
4. **Log**: Output one line: `[Step X/Y] <commit-hash> <message>` and proceed immediately.

## 4. Completion
1. Run final suite-level check/lint. Max 2 fix attempts on failure.
2. Verify `git status -s` is clean.
3. Output a 2–3 bullet summary of what was implemented.

## 5. Token Guardrails
- **Zero verbosity**: No diffs, code blocks, explanations, or conversational filler in responses.
- **Context hygiene**: Never read whole files when line ranges suffice; filter verbose test outputs (`| tail -n 25`).
- Keep pagers disabled (`GIT_PAGER=cat`).

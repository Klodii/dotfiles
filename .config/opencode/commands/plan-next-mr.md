---
description: Analyze next MR from opencode/roadmaps, plan implementation, and generate a handover
---

Analyze the next MR to implement from `opencode/roadmaps/` and create an actionable handover document in `opencode/handovers/`.

## Context & Discovery
- Target roadmap / MR argument: "$ARGUMENTS"
- Available roadmaps:
!`ls -1 opencode/roadmaps/ 2>/dev/null || echo "No roadmap directory found"`
- Recent handovers:
!`ls -1t opencode/handovers/ 2>/dev/null | head -n 5 || echo "None"`
- Git state:
!`git branch --show-current 2>/dev/null; git log --oneline -5 2>/dev/null || true`

## Reading & Token-Saving Protocol
1. **Locate Target MR**:
   - If `$ARGUMENTS` provides the roadmap or MR name, use that.
   - Otherwise, select the active roadmap and determine the next incomplete MR by checking the latest handover or git log.
   - Use `grep -n` to find the line number of the target MR section in the roadmap file.
   - Use `read` with strict `offset` and `limit` to read **only** that MR's section (and immediately adjacent notes if needed). Do not load the entire roadmap.
2. **Targeted Code Inspection**:
   - Inspect existing files **only** if mentioned in the MR spec or required for imports/types.
   - Limit file reads to <60 lines around target interfaces/schemas. Do not read complete files.

## Analysis Requirements
Synthesize:
1. **Scope & Goal**: Concrete deliverables and non-goals.
2. **Architecture & Design**: Data structures, models, API contracts, endpoints, or state management needed.
3. **Risks & Edge Cases**: Offline states, auth errors, network failures, or dependency ordering.
4. **Verification Plan**: Exact commands/tests to verify implementation (unit tests, build checks).

## Handover Output Format
Format the output matching the `/handover` structure:
- **Objective & Context**: High-level goal and background.
- **Key Decisions**: Architecture decisions, patterns, library choices, and rationale.
- **Current State**: Existing dependencies, foundational classes, or baseline code present right now.
- **Next Steps & TODOs**: Ordered milestone checklist, specific file paths to create/edit, edge cases, and verification commands.
- **Examples / References**: Contract interfaces, JSON payloads, or Gradle/API snippets.

## Persistence & Clipboard
1. Target path: `opencode/handovers/<mr-slug>.md` (e.g., `opencode/handovers/mr-1.1-setup.md`).
2. Write the handover file using `write`.
3. Copy contents to clipboard:
   `cat "opencode/handovers/<mr-slug>.md" | pbcopy`
4. Reply with a 2-sentence confirmation of the generated handover file and target MR.

# Token Conservation & Execution Guidelines

Prioritize token efficiency, minimal context pollution, and precise execution across all tasks.

## 1. Response Economy
- Be direct and concise. Skip pleasantries, affirmations, and introductory/concluding filler.
- Do not explain changes in chat when tool calls or diffs speak for themselves.
- Do not quote back entire files, functions, or user prompts in responses. Provide only targeted code snippets or diff highlights when specifically requested.

## 2. Tool & Context Discipline
- **Reads**: Avoid reading entire files over 100 lines. Use `grep` to find symbols/locations first, then read with `offset` and `limit`.
- **Edits**: Use `edit` for surgical changes. Never rewrite an entire file with `write` unless creating it from scratch or fundamentally replacing it.
- **Shell Output**: Suppress verbose tool output. Pipe noisy commands (`tail -n 25`, `--silent`, `-q`, `2>&1 | head -n 30`). Never dump passing test suites or full logs into context.
- **Searches**: Use specific glob patterns and targeted grep queries to avoid flooding context with massive file lists.

## 3. Execution Standard
- Make minimal necessary changes; do not refactor, reformat, or restyle surrounding code unless asked.
- Verify changes with targeted checks rather than full project builds when possible.
- When an operation succeeds, a 1–2 sentence confirmation or concise summary is sufficient.

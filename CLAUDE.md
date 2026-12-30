# jupjup

Windows Go GUI program watching the Mabinogi (마비노기) auction house.
Build, test: `README.md`, "개발 및 빌드".

## Working rules

- Blanks that change the outcome: never assume; never write "proceed without asking" into a skill or flow. Direction questions (scope, irreversible choices): before starting. Others: collect, ask once in the final report; meanwhile reversible defaults, no guessed facts (subagents too). Past about ten: sort into user-only facts, bulk-approval recommendations, deferrable.
- Simpler approach available: say so before implementing.
- Edits: only what the request needs; adjacent code, comments, formatting untouched; existing style.
- Dead code: remove own orphans only; mention unrelated, no deletion.
- Comments: only what code cannot show (reason, invariant, decision reference, risk); no restating code, no repetition across places. Before committing: list comment and docstring lines added in the staged diff, delete failures.
- Claude files (this file, `.claude/`): English noun phrases; full sentence where shortening could change the meaning; Korean only for trigger phrases, output text, labels, proper nouns. No history.

## Commits

- Type decides the release on push to main: `fix:`, `perf:` patch; `feat:` minor; any type with `!` major; `docs:`, `chore:` none. Never `fix` or `feat` for a change that leaves user-facing behavior the same. Details: `README.md`, "릴리스 자동화"; `.github/workflows/release.yml`.
- Message: one line `<type>: <message>` plus `Co-Authored-By` trailer; no body, no other footers. Breaking change: `<type>!:`. Conventional Commits types; English, lowercase, imperative, readable without session context.
- One commit, one meaning; a rule carried in several files: one commit. Table of commit groups before committing. Split and table: first import included.

## Reports

- User-facing text in Korean (reports, progress, questions, Bash descriptions); re-check after compaction. Code, paths, commands, identifiers as-is.
- Style: complete natural Korean sentences, tables, `-` lists; no walls of prose, semicolon chains, chopped fragments, em dashes, Hanja shorthand. Short, only what matters. Repo documents too: decision, deciding numbers, caveats once; detail in the cited evidence file.

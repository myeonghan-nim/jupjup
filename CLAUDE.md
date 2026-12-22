# jupjup

마비노기 경매장을 감시하는 Windows용 Go GUI 프로그램이다.
빌드와 테스트 방법은 `README.md`의 "개발 및 빌드" 절에 있다.

## 답변 언어

All user-facing text in Korean (reports, progress, questions, Bash descriptions). Re-check after context compaction, where English drift recurs. Code, paths, commands, identifiers stay as-is.

## 커밋

커밋 메시지의 type이 릴리스를 정한다.
main에 푸시되면 `fix:`는 patch, `feat:`는 minor, `feat!:`처럼 `!`가 붙으면 major 릴리스가 나가고, `docs:`와 `chore:`는 릴리스를 내지 않는다.
그러므로 사용자에게 가는 동작이 바뀌지 않은 변경에 `fix`나 `feat`를 붙이지 않는다.
동작과 근거는 `README.md`의 "릴리스 자동화" 절과 `.github/workflows/release.yml`에 있다.

메시지 형식은 아래와 같다.

One line `<type>: <message>` + `Co-Authored-By` trailer only. No body, no other footers; breaking change = `<type>!:`. Conventional Commits types; message in English, lowercase, imperative, readable without session context (no `R1`, `Phase 2`). One commit carries one meaning: split by unit (a rule change, a tool with its test, a skill, a vendored plugin), and a rule carried in several files changes in one commit. Show the groups as a table before committing; the split and the table apply to a first import too.

## 보고와 문서

Report style: complete natural Korean sentences with tables and `-` lists; no walls of prose, no semicolon-chained or chopped fragments, no em dash, no Hanja shorthand (比). Only what matters, short. This holds for documents written into a repo (decision records, READMEs) too: state the decision, the numbers that decide it and the caveats once, and leave detail to the evidence file it cites.

## 주석

Comments: comment only what the code cannot show (reason, invariant, decision reference, risk). Never restate the code, repeat one sentence at several call sites, or state the same thing in two places. Before committing, list the added comment and docstring lines from the staged diff and delete those that fail this.

## 코딩 원칙

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

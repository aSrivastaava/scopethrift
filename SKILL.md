---
name: scopethrift
description: Use for any coding task (feature, bug fix, refactor, tests) to cut token usage while keeping full tests and review. Works alone or alongside Superpowers.
---

# Scopethrift

Spend tokens on decisions, code and verification. Save them on re-reading, noisy output, needless agents and rework. If saving tokens would conflict with the quality floor, the quality floor wins.

## 1. Size the task first

| Size | Signs | Process |
|---|---|---|
| Small | 1-2 files, clear outcome, low risk | Edit directly, run the related test. No plan file, no subagents. |
| Medium | One feature, several files | Plan of 15 lines or fewer in a file, build inline, one review at the end. |
| Risky | Auth, permissions, payments, personal data, migrations, concurrency, public API changes | Full plan, tests first, separate review. Never shorten this path, even for a one-line change. |

If the task grows past its size, move up a row and say so. If the request is ambiguous in a way that changes the design, ask one batch of questions before writing code: rework is the largest waste.

## 2. Read narrowly

- Search for the symbol or string first, then read only the matching ranges. Use go-to-definition when a language server is available.
- Read a whole file only when it is short or you are changing its structure.
- Always read the code you will edit, its callers and its existing tests. Never guess an API to avoid a read.
- Do not re-read a file that has not changed since you last read it, unless its contents are no longer in context.
- Skip generated files, lockfiles, build output and vendored code unless they are the subject.

## 3. Keep tool output small

- Use quiet flags and run only related tests while working.
- Send long output to a log file, keep the command's real exit code, then look at the failures. Example:

```bash
log=$(mktemp); ./mvnw -q test -Dtest=QuizServiceTest >"$log" 2>&1; code=$?
[ $code -eq 0 ] && echo PASS || { grep -nE 'ERROR|FAIL' "$log" | head -40; echo "exit $code, full log: $log"; }
```

- If the filtered output does not explain the failure, read more of the log. Never report a pass from filtered text alone; use the exit code.
- Limit diffs, logs and queries to the paths or rows needed.

## 4. Edit and reply economically

- Make targeted edits. Do not rewrite a whole file for a small change.
- Batch independent reads and commands into one turn.
- Do not paste code back into chat after editing it.
- Final reply: what changed, how it was verified, anything unresolved. No preamble or recap.
- Write specs, plans, review findings, commit messages and code comments in full, clear sentences. Never compress these.

## 5. Use subagents only when they pay

Use one only for:
- noisy exploration where a short summary is all you need, or
- independent review of risky work.

Give it the exact goal, the relevant paths and a required short output format. Use a smaller model for simple lookups when available. Do not run agents in parallel on code that shares files or an unsettled interface.

## 6. Hand off instead of dragging history

At a natural boundary (plan approved, feature finished, topic changed), write or update a short handoff in the plan file: goal, decisions and reasons, files touched, done, next step, how to verify. Then suggest that the user runs `/clear` and resumes from that file. Do not suggest it mid-debugging.

## 7. Stop loops early

After two failed attempts at the same problem, stop editing. State what is known, list the likely causes, and run the cheapest check that tells them apart. If still stuck, ask the user.

## With Superpowers

The user's own instructions decide which workflow runs. Where they leave the choice open:
- Small: skip the full workflow.
- Medium: short brainstorm, short plan, `executing-plans`.
- Risky: the full workflow, with `subagent-driven-development`.

## Quality floor: never skip to save tokens

1. New behaviour has a test. A bug fix has a test that fails without the fix, where practical.
2. Related tests pass during the work. The full suite, type check and lint run once before calling the work done, if the project has them.
3. Review the final diff for correctness, edge cases, error handling, security and leftover debug code.
4. Never weaken, skip or delete a test to get a pass.
5. If something was not verified, say so plainly.

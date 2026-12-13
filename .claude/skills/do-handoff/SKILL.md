---
name: do-handoff
description: Write a STATE.md between two steps so that a fresh session can pick the work back up without rediscovering anything - goal, achievements, decisions, files and commits, evidence, blockers, next action. Use for /do-handoff, "write the STATE.md", "prepare the next session", before a /clear, or when a goal stops as BLOCKED or BUDGET EXHAUSTED (LIMIT_REACHED).
argument-hint: "[what the next session will be for]"
---

# do-handoff

Write **the state of the work in progress** in a short file that a fresh session will read before acting.
It is more reliable than `/compact`: the human reads the file and sees what is kept.

## Steps

1. **Where to write.** In the feature folder: `docs/features/<name>/STATE.md`. With no identifiable feature,
   `STATE.md` at the repository root. If the file exists, read it then **replace it**:
   it describes the current state, not a history.
2. **Verified facts.** Run `git status` and `git log --oneline -5` to cite the real files and commits.
   Rerun the verification command if it is known and fast; otherwise cite the last output seen.
3. **Write** using the template below. If the user gave an argument, orient the file toward what
   the next session will do.
4. **Reread before handing back.** Anything that was not verified during the session is written as an assumption
   ("assumed", "not verified"), never as a fact: the next session will not recheck it.
5. **Summary.** Give the path of the file and the sentence to paste into the fresh session:
   `Read <path>/STATE.md, then <next action>.`

## Template

```markdown
# STATE - <subject>

<date> · branch `<branch>` · end: step finished | DONE | BLOCKED | BUDGET EXHAUSTED

## Objective
What we are trying to achieve, in one or two sentences.

## Achieved
What is done and verified.

## Decisions
Each decision made during the session, with its reason in one line.

## Useful files and commits
Paths and SHAs, with one line on their role.

## Latest evidence
Command run and result (tests, build, empty diff). State what was not verified.

## Blockers
Missing decision, permission or dependency (empty if nothing blocks).

## Next action
One concrete action, and the skill to use (`/do-design`, `/do-issues`, `/do-test-first`, `/do-goal-prepare`, `/do-review`...).
```

## Rules

- Short: one page. Do not copy the spec, the tickets, the goal or the diff: **give their path**.
- Include no secret: no token, password, key, or personal data.
- Do not modify the code: this skill only writes `STATE.md`.
- To pass the work on to another tool, folder or colleague, the same file is enough:
  give them its path rather than pasting its contents into a command.

The next step: `/clear` or a fresh session, which starts by reading `STATE.md`.

---
Adapted from `handoff` by Matt Pocock (github.com/mattpocock/skills, MIT license).

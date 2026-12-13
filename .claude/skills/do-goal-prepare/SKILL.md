---
name: do-goal-prepare
description: Prepare an autonomous goal for a coding agent from a ticket or a request - objective, done condition taken from the test first if one exists, possible endings - and estimate the effort and budget, with justification. Use for /do-goal-prepare, "prepare a goal", "what effort for this task".
disable-model-invocation: true
argument-hint: "[ticket | empty = the current request]"
---

# do-goal-prepare

Write a **goal**: the instruction an agent will carry out on its own. Also estimate the **effort** (how hard the agent
must think) and the **budget** (how much time it has). **Launch nothing**: the goal will be run later.

## Steps

1. **Source.** The ticket given as an argument, otherwise the request in the conversation.
2. **Code.** Read the relevant code. Is there an example to imitate? Tests? How many files will be touched?
3. **Does the test first already exist?** Look for `NN-<slug>.test-first.md` next to the ticket, otherwise
   `docs/features/<short-name>/test-first.md`.
   - **Yes:** do not rewrite the criteria. Put a link to that file in the goal and copy only its
     "Done condition for the agent". If its pre-flight is not checked (☐), write that the goal must not be
     launched before then, and tell the user.
   - **No:** recommend `/do-test-first`. For a very small task, one sentence is enough:
     "it's done when `<command>` passes". Do not invent other criteria.
4. **Questions.** Look for what is not yet decided and would change the visible result, the scope,
   the data, a criterion or the effort. First check whether the ticket, the conversation or the code answer it.
   - Ask **at most 3 questions**, starting with the most important. Offer concrete choices with their
     visible consequence.
   - Wait for the answer before writing the goal if an important decision is still open. If 3 questions are not
     enough, suggest `/do-interview`.
   - If everything is clear, go ahead. Note in the goal the small assumptions the agent may change.
5. **Effort.** It depends on the **uncertainty**, not on the size.

   | Situation | Effort |
   |---|---|
   | The solution is known and an example exists | `low` |
   | The solution is known but needs adapting, tests exist | `medium` (default) |
   | Several architecture choices, or unknown cause (bug, slowness) | `high` |
   | A mistake would be costly (data, security, migration) | `high` + a human validates before acting |

6. **Budget.** It depends on the **size**. Give it in time, not in dollars.

   | Size | Budget |
   |---|---|
   | 1 to 3 files, one slice | about 15 min |
   | 3 to 6 tickets of the same feature | about 1 h, with a checkpoint per ticket |
   | More than 6 tickets, or several components | do not launch: split into several goals |

7. **Write the goal** in `NN-<slug>.goal.md` next to the ticket `NN-<slug>.md` (otherwise `docs/features/<short-name>/goal.md`).

## Template

```markdown
# Goal: <objective in one sentence>

## Context
The ticket or the spec, and what the agent reads first.

## Acceptance criteria
Test first: `<path of the .test-first.md file>`. Done condition: `<command copied from that file>`.
Pre-flight to be checked by the human before launch: <not done ☐ | already done | not applicable>.
(Without a test first file: one line `- [ ] Verifiable with the command <…>`.)

## Effort and budget
- Effort: <low|medium|high>, because <one line>
- Budget: <duration>, because <one line>

## Possible endings
- DONE: all criteria are verified, with evidence.
- BLOCKED: a decision or an access is missing. Say which one and stop.
- BUDGET EXHAUSTED: keep the work done and list the criteria not met.
Two attempts in a row with no progress: stop as BLOCKED.
On BLOCKED or BUDGET EXHAUSTED, write `STATE.md` with `/do-handoff` before stopping.

## Out of scope
What the agent must not touch.
```

Finish by displaying the sentence to give the agent, for example: "Run the goal described in <path of the goal>".

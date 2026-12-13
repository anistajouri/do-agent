# do-agents

**do-agents** is a small kit of skills for working with a coding agent without losing control: you start from an idea, refine it with the agent, split it into tickets, launch the execution in a fresh, capped session, then review the result before the MR. Each step is a short command (`/do-*`) that leaves a readable trace in the repository (spec, tickets, goal, `STATE.md`, review report).

A structured, reusable way of working to guide the agent from the need to the validated result.

**This is a base configuration**, common to all projects: it covers the common thread (idea, spec, tickets, execution, review) and not the business domain. This common thread can be enriched with skills specialized in the technical domain. The other skills and the agents to add to it depend on the target project's activities and its SDLC: fullstack, data, AI, Terraform or platform. A Terraform project will add, for example, infrastructure planning and review skills, a data project skills for models and data quality. See [One agent per role](#one-agent-per-role-optional) for how to distribute these skills.

The skills live in `.claude/skills/`. `.github/skills` is a symbolic link to that folder: Claude Code and GitHub Copilot therefore read the same `SKILL.md` files, written only once.

## From idea to review in 6 commands

Short, readable skills, usable with any coding agent that supports `SKILL.md` files.

```
/do-interview  →  /do-spec  →  /do-issues  →  /do-test-first  →  /do-goal-prepare  →  (launch the goal)  →  /do-review
 the idea         the spec      the tickets     what proves         the goal to launch    one goal,             the decisions
                                                it is done                                one session           to validate

/do-handoff: between two steps, or when the goal stops → STATE.md, read by the next session
```

| Command | What it does | What it produces |
|---|---|---|
| `/do-interview` | Asks you the questions, round by round, with a recommendation for each | A list of decisions (in the conversation) |
| `/do-spec` | Summarizes the decisions into a spec, without re-interviewing you; each value is a number or marked "To be provided by…" | `docs/features/<name>/spec.md` |
| `/do-design` | Draws a simple diagram (7 boxes at most) and a short written decision for each architecture choice. Optional for a small change | `docs/features/<name>/design.md` |
| `/do-issues` | Splits into vertical slices with their dependencies and checkable criteria; publishes them to GitLab or Jira if you ask | `docs/features/<name>/issues/NN-*.md` |
| `/do-test-first` | Makes the criteria observable (Given / When / Then), lists the pre-flight to run yourself, writes the tests seen failing before the code and the done condition for the agent. If the ticket is too vague, sends you back to `/do-interview` | `NN-*.test-first.md` next to the ticket (or `docs/features/<name>/test-first.md`) |
| `/do-goal-prepare` | Prepares an autonomous goal: reuses the done condition from the test first (without rewriting the criteria), the abandon condition, and guesses the effort (uncertainty) and the budget (size) | `NN-*.goal.md` next to the ticket |
| *(launch the goal)* | Runs the goal in a fresh session, with a cheaper model, on autopilot, capped in budget and, outside `/goal`, in retries (see [Launching the goal](#launching-the-goal)) | The code and the goal's evidence |
| `/do-handoff` | Writes the state of the work (objective, achievements, decisions, evidence, blockers, next action) before `/clear`, between two steps or when the goal stops as BLOCKED or BUDGET EXHAUSTED | `docs/features/<name>/STATE.md` |
| `/do-review` | Explains each file in plain English, shows all findings, and only asks you to settle the real decisions (choice, justification, export) | `review/index.html` |

## Test first: the goal's finish line

A goal launched on its own stops at its done criterion: it must therefore exist **before** the code. The tickets' criteria (`/do-issues`) are checkboxes, often vague: `/do-test-first` makes them observable, lists the pre-flight that **you** run by hand, and writes the tests. If the ticket is too vague, it sends you back to `/do-interview`. Then `/do-goal-prepare` reuses only the done condition: the agent sees that the tests fail, then codes until they pass, without ever modifying them to make them pass.

The criterion does not always come from the developer:

| Task | Done criterion | The expected value comes from |
|---|---|---|
| New behavior | Tests written before the code | The spec or the ticket |
| Rewrite, conversion | Empty diff against the reference outputs | The old program, run before the rewrite |
| Indicator (KPI) | Expected values on small datasets | The business |
| Performance | Quantified benchmark | The business or operations |
| Bug | Test that reproduces the bug | The observed bug |

**How much effort to put in?** It depends on how serious a mistake would be: a **critical** change requires a full `/do-test-first` (rejected cases included) and a review by another person; a **low-risk** change can settle for a one-sentence done condition and automated checks. The sheet [Is this change critical?](docs/critical-change.md) gives the four questions to decide.

If a value that must come from the business is missing, the skill does not invent it: it asks for it. The detail is in [Working with an AI agent: what to avoid, what to do](docs/ai-best-practices-avoid-do.md) (practices 1 to 5).

## `/do-review` and the pre-MR workflow

`/do-review` implements three principles of the SDLC framework for AI assistance:

| Principle | What `/do-review` brings |
|---|---|
| **[SELF-REVIEW-BEFORE-MR]** | The author rereads their own diff before the reviewers do. `/do-review` structures this review in HTML with findings and decisions. |
| **[ACCOUNTABLE-AUTHOR]** | The human who submits understands every line and can explain it. The report explains each file in plain English so that the author can check their understanding. |
| **[AI-DISCLOSURE]** | Declare AI assistance with `Assisted-by:` in the commit. The report recalls what the agent did and what the human verified. |

**When to run `/do-review`:**
```
commit → commit → commit → /do-review → fix if needed → MR
         ↑                      ↑
   pre-commit hooks       manual review
   (lint, format)         (just once)
```

For a **critical** change ([see the sheet](docs/critical-change.md)), another person then reviews the result; for a low-risk change, `/do-review` is optional.

`/do-review` does not replace automated checks (lint, tests, integration): it complements them with structured human review. Tests remain indispensable because "the generated output is plausible, passes the syntax and fails at integration; only executed tests reveal it."

## Installation

In this repository, nothing to do: `.claude/skills/` (Claude Code) and `.github/skills/` (GitHub Copilot, symbolic link to the former) are already in place.

In another project, copy the `do-*` folders into the skills folder that your agent reads (for example `.claude/skills/`, `.github/skills/` or `.agents/skills/`).

## Launching the goal

The goal prepared by `/do-goal-prepare` runs in a **fresh session**: one ticket, one session. Use a cheaper model than the one used for preparation, with the done condition (a command) and the goal's limits:

```bash
copilot --agent builder --model <budget-model> --reasoning-effort medium \
  --autopilot --max-autopilot-continues 30 --max-ai-credits 50 \
  -p "Run the goal described in docs/features/<name>/issues/02-export-pdf.goal.md"
```

Beyond the limits, the agent stops and writes where it stands in `STATE.md` (`/do-handoff`). Launch an unattended loop on a branch, under the conditions of the security section of the guide [Best practices with Copilot CLI](docs/copilot-best-practices.md). The options vary by version: check them with `copilot help`.

## Resuming the work

A fresh session knows nothing about the previous one. `/do-handoff` writes what it needs to know in `docs/features/<name>/STATE.md`: objective, achievements, decisions, files and commits, latest evidence, blockers, next action. The file stays in the repository: you reread it before resuming, and you see what is kept.

| When | Who runs `/do-handoff` |
|---|---|
| Between two steps (spec → tickets, ticket → ticket), before `/clear` | You |
| The goal stops as BLOCKED or BUDGET EXHAUSTED | The agent, before stopping |

To resume, lift the blocker if there is one, then open a fresh session:

```bash
copilot --agent builder --model <budget-model> --reasoning-effort medium \
  -p "Read docs/features/<name>/STATE.md, then <next action>"
```

The file copies neither the spec, nor the tickets, nor the diff: it gives their paths.

## One agent per role (optional)

The skills are the common thread; the AI-SDLC forms the stages of the lifecycle, through the agents. Skills are sorted by role. Each agent loads only the skills of its role, with its own effort and its own permissions. The `do-*` skills cover the first three roles; `deployer` and `operator` rely on your team's delivery and operations skills.

| Role | Scope | Skills | Recommended effort | Permissions |
|---|---|---|---|---|
| `designer` | Business design, application and infrastructure architecture, contracts and acceptance criteria | `do-interview`, `do-spec`, `do-design`, `do-issues`, `do-test-first`, `do-goal-prepare`, `do-handoff` | `medium`, `high` if the architecture is ambiguous | read-only, plus writing in `docs/` |
| `builder` | Implementation of code, infrastructure and tests; fixes until the objective is met | `do-handoff` (at the end of a goal, on BLOCKED or BUDGET EXHAUSTED) | the one stated in the goal | writing in the code and the tests, plus `STATE.md` |
| `validator` | Functional validation, code reviews, architecture and security checks; analysis of the evidence produced by the tools | `do-review` | `high` | read-only, except `git diff` and writing the HTML report |
| `deployer` | CI/CD pipelines, release preparation, promotion between environments, deployment and rollback | the team's delivery skills (pipeline, deployment) | `medium` | controlled delivery permissions |
| `operator` | Operations: reliability, observability, incidents, maintenance, capacity and cost optimization | the team's operations skills (observability, incidents) | `medium` | to be set by the team; read-only by default on production |

Example with Copilot CLI: one skills folder per role, chosen at launch.

```bash
export COPILOT_SKILLS_DIRS="$HOME/agent-designer/skills"
copilot --agent designer --reasoning-effort medium
```

## GitLab and Jira: never showing a token to the agent

`/do-issues` can publish the tickets to GitLab or Jira, but only if you ask. The agent never reads `.env` or a token. It is the command-line tool that authenticates:

1. **You** log in once, in your terminal and outside the agent's session, preferably with the system keyring:
   `glab auth login --use-keyring` for GitLab, or the login of the team's Jira CLI or MCP server.
2. **The agent** only runs `glab issue create …`. The token stays in the keyring, it never goes through the conversation.
3. **Forbid reading secrets** when launching the agent, for example with Copilot CLI:
   `--deny-tool='read(.env)' --deny-tool='shell(printenv)' --deny-tool='shell(env)'`.

This protection prevents accidents, not a hijacked agent: an agent that can run `glab` can also act on GitLab in your place. So use a token limited to the project and short-lived.

## Best practices

The guide [Best practices with Copilot CLI](docs/copilot-best-practices.md) covers the budget, control (without "vibe coding"), security, memory between sessions, bugs, framing the loop and AI-assisted contribution (tests, disclosure, review).

To read what `/context` and `/usage` return (space used, prompt cache, AIC credits and plan), see [Understanding `/context` and `/usage`](docs/context-usage.md).

## Going further (optional)

Two tools can reduce token consumption, but they are **not part of the kit**: they require installing third-party software and carry some risks (see the last column).

| Tool | What it does | When it's worth it | The risk |
|---|---|---|---|
| **`rtk`** | Compresses the output of chatty commands (`git`, tests, `docker`) to save tokens | You pay per token and run long sessions | It filters, deduplicates and truncates: it can hide a detail useful for diagnosis |
| **`graphify`** | Builds a knowledge graph of the repository, to explore it | A very large repository you don't know | The graph becomes stale as soon as the code changes, and token consumption can explode if its generation and its injection into the context are not controlled |

These are optional optimizations: adopt them only if a **measured** gain (total cost, time, quality of results) justifies it.

## Credits

`do-interview`, `do-spec`, `do-issues` and `do-handoff` are adapted from the skills `grilling`, `to-spec`, `to-tickets` and `handoff`
by Matt Pocock, [github.com/mattpocock/skills](https://github.com/mattpocock/skills), MIT license.

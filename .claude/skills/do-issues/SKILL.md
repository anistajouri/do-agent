---
name: do-issues
description: Split a spec, a plan or the conversation into "tracer bullet" tickets (vertical slices) with their dependencies, one Markdown file per ticket. Use for /do-issues, "split into tickets", "write the issues".
disable-model-invocation: true
---

# do-issues

Split the work into **tickets**. Each ticket is a **vertical slice**: a small, complete path, from the
data to the screen, that works on its own. For each one, note the tickets that **block** it (to finish before it).

## Steps

1. **Context.** Start from the conversation, or from the file given as an argument
   (by default `docs/features/<short-name>/spec.md`). Also read `design.md` in the same folder if it exists:
   its diagram shows where to cut.
2. **Code.** Read the relevant code. If a small preparatory cleanup makes the rest easy, make it the first
   ticket: "first make the change easy, then make the easy change".
3. **Split.** A good ticket:
   - crosses all the useful layers (data, API, screen, tests) along a narrow but **complete** path;
   - can be demonstrated or verified on its own;
   - fits in a single agent session.
4. **Validation.** Show the numbered list (title, blocked by, what the ticket makes possible) and ask:
   are the tickets too big or too small? are the dependencies right? should any be merged
   or split? Repeat until the user agrees.
5. **Writing.** One file per ticket: `docs/features/<short-name>/issues/NN-<slug>.md`, numbered
   from `01`, blocking tickets first.
6. **Publishing, only if the user asks.** Create the tickets in order (blocking ones first),
   then note the resulting identifier at the top of each file.
   - GitLab: `glab issue create --title "<title>" --description "<file contents>"`.
   - Jira: with the tool the team has already configured (CLI or MCP server).
   Before the first ticket, check the connection (`glab auth status`). If you are not logged in, stop and
   ask the user to log in **in their own terminal** (`glab auth login`).
   Never read `.env`, a token or a credentials file, and never write a token in a command.

## Ticket template

```markdown
# NN: <Title>

**To build:** the end-to-end behavior, as the user sees it.

**Blocked by:** NN, NN, or "None (can start right away)".

**Status:** ready

- [ ] Verifiable acceptance criterion 1
- [ ] Verifiable acceptance criterion 2
```

Each criterion gives an **observable value** (threshold, duration, name, channel) or says "To be provided by <who>": do not
invent it. These are checkboxes: `/do-test-first` will turn them into tests.

No file paths and no code in the tickets.
Next step: `/do-test-first` on **each** ticket, then `/do-goal-prepare`.

---
Adapted from `to-tickets` by Matt Pocock (github.com/mattpocock/skills, MIT license).

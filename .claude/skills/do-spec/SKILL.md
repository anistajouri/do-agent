---
name: do-spec
description: Turn the current conversation (often after /do-interview) into a local Markdown spec, without a new interrogation. Use for /do-spec, "write the spec", "write the PRD".
disable-model-invocation: true
---

# do-spec

Write the **spec**: a short document that says what we are building and why, based on what has already been
decided in the conversation. **Do not re-interview the user**: if an important decision is missing,
write it under "Open questions" and offer to rerun `/do-interview`.

## Steps

1. **Code.** Read the relevant code, if you haven't already. Reuse the project's vocabulary and respect the
   decisions already made (ADRs, README).
2. **Entry point.** Find the highest place where the feature can be tried end to end
   (an API, a command, a page) and have it validated with a single question.
3. **Concrete values.** If a story contains a value (threshold, duration, name, channel, format), write it
   **as a number**, or write "To be provided by <who>". Never invent it. The precise criteria
   (Given / When / Then) come later, with `/do-test-first`.
4. **Write** `docs/features/<short-name>/spec.md` using the template below.

## Template

```markdown
# <Feature title>

## Problem
The problem, as the user sees it.

## Solution
The solution, as the user sees it.

## User stories (what each person wants)
1. As a <actor>, I want <feature>, so that <benefit>.
(Long list: cover every case, including errors.)

## Implementation decisions
One line per decision: modules created or modified, interfaces, API contracts, data schema.
No file paths and no code: they go stale quickly.
The diagram and the rationale for architecture choices go in `/do-design`, not here.

## Tests
What we test (what the user sees, not internal details), at which level, and which existing tests serve as a model.

## Out of scope
What we are not doing.

## Open questions
What remains to be decided (empty if everything is decided).
```

The next step is `/do-design` (diagram and architecture decisions; optional for a small change),
then `/do-issues`.

---
Adapted from `to-spec` by Matt Pocock (github.com/mattpocock/skills, MIT license).

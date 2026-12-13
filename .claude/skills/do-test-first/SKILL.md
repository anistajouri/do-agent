---
name: do-test-first
description: Write the test first for a ticket or a task, step by step for a beginner - criteria in plain sentences (Given / When / Then), the tests that verify them (code collapsed), the proof that they fail before the code, and the done condition to give the agent. Use for /do-test-first, "write the tests first", "how do we know it's done", "test first".
disable-model-invocation: true
argument-hint: "[ticket or description | empty = the current request]"
---

# do-test-first

Before letting an agent code, write **what will prove it is done**. An agent can declare itself "finished" on its
own; a command that passes or fails is not up for debate. This skill guides you step by step. It **does not write
the feature code**: only the criteria, the tests and the done condition.

```
/do-issues  →  /do-test-first  →  /do-goal-prepare  →  (launch the goal)  →  /do-review
 the tickets    what proves         the goal reuses
                it is done          this done condition
```

A ticket's criteria (`/do-issues`) are checkboxes: they say *what* to verify, not *how*.
Here, we make them **observable** (a value, a command). If we can't, the ticket is too vague:
go back up to `/do-interview`.

## Steps

1. **Source.** The ticket given as an argument, otherwise the request in the conversation. Read the relevant code and
   find the test tool the project already uses (do not add a new one without saying so).
2. **Pre-flight: the list you run yourself.** Before writing a test, list the `gcloud`,
   `kubectl` or shell commands, **read-only**, that verify what the code assumes: the real state, the permissions,
   the current tests, a version, a service that responds. For each one: the exact command and the **expected
   result**. You run them yourself (the account, the project and the permissions are yours) and note each
   result with its date. The agent does not run them. If one line fails: do not launch the goal.
   Never a command that changes something or targets production.
3. **Size.** Choose the shape of the done condition:

   | Size | Shape |
   |---|---|
   | Small, in conversation | One sentence: "it's done when `<command>` passes" |
   | One ticket | 3 to 7 criteria in sentences, one test each, seen failing before the code |
   | Large | Split first (`/do-issues`), then one `/do-test-first` per ticket |

4. **Criteria in plain sentences.** Write each one like this: **Given … / When … / Then …**, with an
   observable result. Refuse "it works" or "it's clean". A value that depends on the business
   (threshold, duration, name, channel) comes from the human: never invent it.
   **Ticket too vague: stop and send back to `/do-interview`.** That is the case if a criterion cannot
   be written as "Given / When / Then" with an observable value, or if more than 3 values are missing.
   Then write no test and no file. Display the list of vague criteria, with for each the question that is
   missing, then: "Run `/do-interview` on these points, then come back to `/do-test-first`."
   If only 1 or 2 values are missing, ask for them here (at most 3 questions) and continue.
5. **How each criterion will be proven.** One means per criterion, from the most reliable to the least reliable:
   an automated test, a check script, a command run after deployment, or a **human gate**
   (a human reads and decides). Also say **what the test does not prove** (the real deployment, the load,
   the behavior in production).
6. **Write the tests, without the feature code.** Name each test like a sentence
   (`given_…_when_…_then_…`). The error message says what was expected.
7. **See them fail.** Run them: they must be **red for the right reason** (the function or the
   resource does not exist), not because of a typo. A test that is already green before the code proves nothing:
   fix it. If the code already exists, **change a value** (a threshold, a name) and check that the test turns red.
   Never run a command that modifies infrastructure or data (deployment, `apply`, migration):
   that is a human gate, to be written as such.
8. **Write the file** (template below). The criteria stay visible; **the test code is in a collapsed
   `<details>`**, so that a reader understands without reading the code. Where to write it:
   - the source is a ticket `docs/features/<name>/issues/NN-<slug>.md`: write `NN-<slug>.test-first.md`
     **next to it** (one file per ticket, nothing is overwritten);
   - small task with no ticket: `docs/features/<name>/test-first.md`.
9. **Summary.** Give the path of the file, the state of each test (red, green, not run) and the sentence to give
   the agent, then offer `/do-goal-prepare` to turn it into a goal. Remind that the goal is only launched
   after **you** have checked the pre-flight.

## Template

````markdown
# Test first: <objective in one sentence>

## Pre-flight (to run yourself before the goal)

| Command (read-only) | Expected result | OK? |
|---|---|---|
| `…` | … | ☐ |

## What we want to guarantee

| ID | Given | When | Then | Proof | Before the code |
|---|---|---|---|---|---|
| T1 | … | … | … | automated test | red |
| T2 | … | … | … | human gate | n/a |

## How to run it
`<command>`: shows pass or fail for each criterion.

<details>
<summary>Test code: <code>path/to/file</code></summary>

```<language>
…
```

</details>

## What these tests do not prove
- …

## Done condition for the agent
Done when `<command>` passes on the final state. Never modify a test to make it pass.
Two attempts in a row with no progress: stop and say so.
````

## Rules

- Never modify a test to make it pass: if the test is wrong, say so and have the human fix it.
- Invent no test result, no expected value, no human validation: write "not run" when that is the case.
- An irreversible action (data, migration, deployment) is **never** a criterion of an autonomous goal: human gate.
- Short sentences; define each technical term the first time it appears.

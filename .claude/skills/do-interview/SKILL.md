---
name: do-interview
description: Relentlessly interview the user about an idea, a plan or a design until you reach a shared understanding. Use for /do-interview, "grill me", "challenge my idea", "ask me the questions", before writing a spec.
---

# do-interview

Interview the user until you share the same understanding of the idea.
See the idea as a **decision tree**: each decision opens the decisions that depend on it.

## Steps

1. Work in **rounds**. In each round, ask every question that can be settled
   *now*, that is, the ones that depend on no answer still open.
2. Number each question and give your recommendation. Phrase it so that "yes"
   accepts your recommendation:

   ```
   ❓ **Q1 - <title>**: <question, with the options if useful>

   ➡️ <your recommendation>

   ---
   ```

3. Wait for the answers. They unlock new questions: recompute and ask the next round.

## Rules

- **Facts are your job.** Anything you can find in the code, the files or the tools,
  go and find it yourself: never ask the user for it.
- **Decisions are theirs.** Propose, but never decide for them.
- Stop when no branch is still open or silently assumed.
  Then summarize the decisions made in a short list.
- Write no code and no file: the next step is `/do-spec`, once the user
  confirms that you are aligned.

---
Adapted from `grilling` by Matt Pocock (github.com/mattpocock/skills, MIT license).

<!-- audit-ignore-file: A006 -->
<!-- prompt-lint-ignore-file: all -->
# What the linter cannot see

Judgment items for the reviewing pass. None are detectable by pattern. Quoted lines
are examples, not instructions.

For a memory file, a repository, or an agent setup, also run the checks in
`harness-practices.md#checks` (C001–C013), which ask whether a line belongs there at
all. Hold every deletion against `harness-practices.md#what-stays`.

- **An instruction that restates default behavior.** The most common defect in
  an older document. For the longest sections, ask what the model would do
  without them; if the answer is "the same thing," delete.
- **A missing reason.** "Never use ellipses" underperforms "your response is
  read aloud by a text-to-speech engine, which cannot pronounce ellipses."
- **Unstated scope.** Models do not silently generalize an instruction from one
  item to another. "Apply this to every section, not just the first" is
  necessary, not redundant.
- **Prescriptiveness out of proportion to fragility.** Step-by-step scripting
  belongs to operations that break when improvised. Elsewhere it degrades
  output: state the goal, the constraints, and the output contract.
- **A missing output contract.** Exact section names and finding format, where
  anything downstream merges the result mechanically.
- **A caution whose reason is gone.** Memory files, notes, and instruction files
  collect "never" rules, some written by the model itself. Fable 5.2 applies
  them as written, and Opus 5.6 treats notes and other agents' warnings as rules,
  so both ask for approvals nobody needs. For each one,
  ask whether the incident behind it can still happen; delete it if not.
- **An absolute rule without its exception.** "Never push" plus a separate
  "approved steps may proceed" line leaves the model refusing an approved step.
  Put the exception in the rule: "get a go-ahead before pushing."
- **An approval rule that names a category instead of actions.** "Ask before
  sending messages outside this conversation" also blocks routine requests to
  colleagues. Name the exact actions that need approval, and the routine ones
  (safe retries, for instance) that do not.
- **A hard style limit.** Word counts per sentence and one-idea-per-line rules
  are followed to the letter and make prose choppy. Describe the reader instead.
- **A token budget written into the prompt.** Its size changes how much Fable
  5.2 spends; test the task without it.
- **Silence about code ownership.** Whether the model merges duplicated code and
  fixes nearby problems, or adds beside the existing structure and reports them,
  follows what the prompt says about whose code it is. A document for a coding
  agent should say which one it wants.
- **Uncalibrated length.** If a document is a deliverable, say how long or how
  complete it should be. Older models ran long; Opus 5.6 can be too terse, so an
  inherited "be concise" line may now cut content.
- **A writing-style rule with no scope.** In a memory file it reaches replies,
  progress updates, docs, and product text alike. Opus 5.6 follows "drop articles" or
  "sacrifice grammar for concision" literally and becomes hard to read: delete it. A
  rule that serves the reader's own needs stays, scoped: "This is for your replies to
  me. Write docs and product text for their own readers."
- **A limit that may not be real.** "You have 10 minutes" or "tokens are limited"
  makes the model plan around it and cut work short. Keep it only if something
  enforces it.

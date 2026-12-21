<!-- audit-ignore-file: A006 -->
<!-- prompt-lint-ignore-file: all -->
# Harness practices

Where an instruction belongs, which ones the harness should enforce, and which
scaffolding current models have outgrown. `rules.md` judges how a line is worded;
this file judges whether it should be a line at all. Read it when the target is a
repository, a memory file, or an agent setup rather than a single prompt.

Quoted phrases below are examples, not instructions. Sources and dates:
`sources.md`. Where two sources disagree, the newer one is followed and the
difference is noted.

## Table of Contents

- [Two kinds of instruction](#two-kinds-of-instruction)
- [Where a line belongs](#where-a-line-belongs)
- [What a memory file holds](#what-a-memory-file-holds)
- [Scaffolding to retire](#scaffolding-to-retire)
- [Give it a check to run](#give-it-a-check-to-run)
- [Subagents: keep or fold](#subagents-keep-or-fold)
- [Tools and examples](#tools-and-examples)
- [Unattended runs](#unattended-runs)
- [What stays](#what-stays)
- [Removing parts safely](#removing-parts-safely)
- [Checks](#checks)
- [Built-in audits](#built-in-audits)

---

## Two kinds of instruction

| | Claude decides | The harness enforces |
|---|---|---|
| What to do | prompt, CLAUDE.md, skills | hooks, skills only the user can start |
| What it can touch | auto mode's classifier | deny rules, strict sandbox, managed settings |
| When it is done | a request for evidence, `/goal`, `/code-review` | tests, typecheck, `Stop` hook, CI |
| What it spends | effort | `--max-turns`, `--max-budget-usd`, a spend limit |
| Who has the last word | Claude's summary | branch protection, a person who approves the merge |

The left column is the default. Almost every guideline has exceptions, and current
models judge them well with the code in front of them. The right column is for a
rule with **zero** exceptions. To decide, ask whether one mistake can be taken back:
wrong code can be reverted, so leave it to the model; discarded uncommitted work, a
leaked key, or a publish cannot, so enforce it. Two signals that a line is in the
wrong column:

- A line that is still missed after emphasis was added. Either the file is too long
  and the line gets lost, or the rule cannot bend and belongs in a hook or deny
  rule. More emphasis fixes neither.
- A hook that enforces a preference. Delete it and let Claude decide.

Limits worth knowing before proposing a move:

- A `prompt` or `agent` hook asks another model, so it is not deterministic. Use
  `command`, `http`, or `mcp_tool`, and add `onFailure: "block"` where a crashed
  check must also stop the action.
- Deny rules hold in every permission mode, but match tool calls, not intent: a
  `Read(./.env)` rule covers `cat .env` and not a script that opens the file. The
  sandbox covers that case.
- A `PostToolUse` hook on `Edit|Write` does not see files changed by `sed -i`.
- After moving a rule to a deny rule or hook, keep one plain sentence of it in
  CLAUDE.md. Auto mode's classifier and Project threads read that file.
- An **allow** rule skips auto mode's classifier. One left from approving by hand,
  such as `Bash(git push *)`, also matches `git push --force`. List old allow rules
  for removal.
- A boundary stated only in the conversation can be lost at compaction.
- Enforcement does not follow the repository everywhere:

| | Local | Cloud session, one repo | Project thread in the cloud |
|---|---|---|---|
| Root CLAUDE.md, CI on the PR | yes | yes | yes |
| The repo's deny rules and hooks | yes | yes | **no** |
| `~/.claude/settings.json` (sandbox, `autoMode`) | yes | no | no |

  Where threads or several-repo cloud sessions do the work, only CI and branch rules
  enforce anything.

## Where a line belongs

| The line is… | Put it in | Loads | After compaction |
|---|---|---|---|
| A fact every session needs | root CLAUDE.md / AGENTS.md | session start | re-read from disk |
| A rule for one part of the code | `.claude/rules/*.md` with `paths:`, or a CLAUDE.md in that directory | when Claude works on a matching file | loads again on demand |
| A procedure or team knowledge | a skill | name and description at start, body when invoked | the first 5,000 tokens of each invoked body return, within a shared budget, oldest dropped first: put what matters near the top |
| A procedure with side effects | a skill with `disable-model-invocation: true` | only when the user starts it | as above |
| "Every time X, do Y" / "never do X", no exceptions | hook, deny rule | on the event | unaffected |
| A personal preference | `~/.claude/`, `CLAUDE.local.md` | session start | re-read |
| Heavy work whose reading is not needed later | a subagent | on spawn | only its result is in context |

Traps:

- A rule file without `paths:` loads every session, so it saves nothing over
  CLAUDE.md. A `paths:` rule does not load when a file is changed by a shell command.
- `@path` imports organize a file; they do not reduce its context cost.
- By default Claude Code reads AGENTS.md only when no CLAUDE.md or CLAUDE.local.md
  exists in the working directory or above it. A repository with both needs
  `@AGENTS.md` in CLAUDE.md; adding a CLAUDE.local.md alone also switches AGENTS.md off.
- A custom output style replaces the default software-engineering instructions
  unless its frontmatter sets `keep-coding-instructions: true`.
- Block-level HTML comments in CLAUDE.md are stripped before loading: a free place
  for notes to maintainers.

## What a memory file holds

The test for each line: could Claude find this by reading the code, and would it
actually go and look? If both are yes, leave it out. The same test applies to skill
bodies. What passes:

- The exact commands that confirm work here: test, typecheck, lint, and how to run
  **one** test file. This is the most valuable line in the file.
- Places where the code misleads: a common pattern new code must not copy, a
  directory that looks unused and is not.
- Decisions that are not in the repository, and what needs a person's review.
- Anything corrected twice already.

What fails: directory layouts, architecture overviews, dependency lists, and
conventions visible in the code. Older guidance (*Steering Claude Code*, June 2026)
still listed directory layout as CLAUDE.md content; the current best-practices page
retires it. Keep a layout note only where the layout misleads.

Target under 200 lines (`rules.md` D001).

## Scaffolding to retire

Each was good advice for an earlier model. A finding names the replacement.

| Leftover | Now |
|---|---|
| Aggressive context saving ("the context window is your main constraint") | Windows are 1M and compaction is automatic. Keep `/clear` between tasks |
| IMPORTANT / ALL CAPS on a missed line | Plain wording; then a shorter file, or a hook (`rules.md` P004) |
| Subagents to protect the context window, or to get a better answer | Delegate for parallel work, noisy output, or independent review only |
| "think hard", "think harder", "be thorough" | `effort`. `ultrathink` is a real Claude Code keyword for one turn: leave it |
| "keep going", "loop until done", "don't be lazy" | Delete, and give a check to pass. Unattended: `/goal` or a `Stop` hook (`rules.md` P017) |
| Architecture and file layout in CLAUDE.md | Delete |
| A plan or todo step the model must perform, re-planning at fixed intervals | Goal, constraints, and what done looks like |
| Context resets and session rotation | One session with compaction |
| A reviewer on every step at the lead's own tier | One check of the finished result against written criteria |
| Rules repeated on a cadence, or restated in several files | Say it once, where it is acted on |
| A line added for a mistake made months ago | Delete it and see whether the mistake returns |
| A token budget or countdown sized for an older model | A limit sized to the work, shown to the model; keep a hard cap as a backstop |

What leftovers cost, measured one at a time on Anthropic's small support-desk
benchmark with no gain in accuracy (illustrative, not a forecast): re-checking after
each action +23% cost per ticket, a reviewer on every tool call +89%, mandatory
delegation +55%, "be extra careful" +11%. A budget set too small cut late tasks
resolved from 100% to 41%, although nothing enforced it.

"Be ambitious" is not on the list. It tells Claude how much scope you want, which it
cannot see, and it helps on a task that should be built out fully. As a standing rule
it invites scope expansion.

## Give it a check to run

Claude stops when the work looks done. Something that returns pass or fail (a test,
an exit code, a linter, a fixture diff, a screenshot beside the mockup) lets it close
the loop itself. In order of strictness:

1. In the prompt: "run the auth tests after, and keep going until they pass".
2. `/goal <condition>`: a separate model checks the condition after each turn. For
   long background runs.
3. A `Stop` hook that exits 2 and prints the reason to stderr. After eight blocks in
   a row with no tool call between them, the turn ends anyway
   (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`). Exit 1, the usual code of a failed test, is
   read as a broken hook and lets Claude finish: convert it to 2. Have the script give
   up after about three tries, and keep it fast, since it runs at the end of every turn.
4. A reviewer that did not write the code: `/code-review`, or a subagent given the
   diff and the spec.

Ask for evidence (the command and its output), not "all tests pass".

A review **against a spec** should say to report gaps that affect correctness and
skip style; a reviewer asked for problems always finds some, and fixing them all
adds needless layers. This does not contradict `rules.md` P002: "skip style" names a
concrete category, while "only important issues" is a vague bar that hides bugs. Limit
the rounds too, and cap style nits: Claude fixes every nit it is shown, and each fix
starts another review. Reviewer criteria go in `REVIEW.md`, which Code Review and
`/code-review` read.

**Set the amount of checking.** Opus 5.6 tests more than earlier models without being
asked, and waits for it. A repository with a slow suite benefits from a CLAUDE.md line
that says how much is enough: tests for the change once, the full suite once at the
end, no benchmarks or repeat runs unless asked, and as much as needed for a migration
or a bug that is hard to reproduce. This limits checking, so it is not `rules.md` P001.

**Protect the checks.** Claude can edit a test until it passes. In a repository where
it works unwatched, deny edits to the acceptance tests, the check script, hooks, and
settings, and list the same paths in CODEOWNERS with a required review. One script
(`scripts/check.sh`, say) that the `Stop` hook and CI both run keeps them in step.

**A `verify` skill** that says how to start the app and try a change is the kind of
skill Anthropic found raised output quality most. It is still an instruction, not a
gate.

## Subagents: keep or fold

A single agent with skills often beats a set of specialists on quality, cost, and
latency. Specialists split by team, product, or topic start cold, re-read what the
lead knew, and hand back a lossy summary. Keep a subagent only where one of these
holds:

- One loop shows **measured** degradation from context size.
- The work runs in parallel and its context can be thrown away.
- One agent picks the wrong tools even with rarely used ones deferred, or two
  domains' instructions conflict.
- It needs narrower permissions than the lead, or a fresh view of finished work.

Divide by the context a piece needs, not by role. To fold: build an end-to-end eval
first (ten tasks is a start), fold one specialist at a time into a skill plus its
tools, run each task more than once, and look at which tasks flipped rather than the
total score. Keep the subagent if the folded version is worse.

A standing order to delegate is `rules.md` P009. Caps, when-not-to-delegate rules,
and rules for handling results are not that pattern.

In the user's own setup, tier choice and coordination shape belong to the
`orchestrating-models` skill; cite it instead of restating it.

## Tools and examples

Examples of **tool use** narrow the model to the paths shown. Put the effort into the
interface: parameter names, enums that carry the intent, a description that says what
the tool does, when not to use it, and what it does not return. Examples of **output
format** still work and stay (`general-practices.md#examples`).

- Prefer a few general tools (shell, SQL) to many single-purpose ones, whose author
  decided in advance what can be done. Keep a narrow tool that enforces a boundary or
  has tested better.
- In a skill, the part worth most is the list of gotchas: failures Claude really hit.
  General knowledge and step-by-step commands it could work out are the part to cut.
- A guard wanted only sometimes (block deletes while touching production) can be a hook
  in a skill's frontmatter, active only once that skill is invoked.
- State how to use a tool once, in its description, not again in the system prompt.
- Tool choice degrades somewhere past 30–50 loaded definitions; defer the rare ones.
- A spec in code (an HTML mockup, a test suite, a rubric, a reference implementation)
  steers better than prose describing it.
- Conflicting instructions ("document as appropriate" in one file, "do not add
  comments" in another) cost thinking on every request even when resolved correctly.

## Unattended runs

Before a run nobody watches, the prompt or configuration answers five questions:

1. Does it know what done looks like?
2. Can it check its own work?
3. What may it touch? (permission rules, sandbox, worktree, the one branch)
4. What stops it? (`--max-turns`, `--max-budget-usd`)
5. Where does the result go, and who signs off?

Also:

- Give the goal and how it will be scored, and leave the route open. Say that nobody
  will answer questions, and which small decisions it may make itself.
- Show real limits. Without a clock the model misjudges a timeout, starting work it
  cannot finish or stopping early.
- Give it a way to report a problem with the task or environment (a missing file, a
  dead credential) instead of working around it. The reports show harness faults.
- For work people will look at, ask for a critique by a fresh subagent and another
  pass, with a cap on rounds.

## What stays

A pattern match is not a finding. Leave these alone:

- Context only the author knows, and the reasons behind constraints. Length alone
  never justifies a deletion.
- Exact scripts for fragile operations: destructive commands, auth, release steps.
- Confirmation for destructive, irreversible, outward-facing, or shared-resource
  actions. Narrow a vague gate to named actions; do not remove it. Flag a gate a
  person set on purpose instead of rewriting it.
- Deterministic checks, permission boundaries, and safety reviewers.
- A check of the finished work against written criteria.
- Prohibitions against a failure that still happens on the current model.
- Working redundancy: two copies that agree are a preference, not a defect.
- Trigger wording in a skill's `description`, which may be firmer than body text.
- Text a per-model guide says to add for a behavior the repository shows.
- A component with a measured win on the current model.

An audit that finds nothing changes nothing.

## Removing parts safely

Every harness part encodes something a model could not do. For each one ask which
failure, on which model, it was added for (`git blame`, commit messages), and whether
that failure still happens. Then sort it:

| Class | Example | Action |
|---|---|---|
| Guard the model now supplies itself | forced planning, read-before-edit reminders | remove, one at a time |
| Per-model setting | delegation, verification, updates, autonomy | re-set from the model's guide, never wholesale |
| Measured value | effort, caps, timeouts, budgets | measure again; do not guess a new value |
| Fact or capability it cannot supply | permissions, environment facts, what the user sees | keep |

- **One part at a time.** Removing everything at once hides which part mattered.
- **Measure on real tasks**, including the hardest it fails today; easy tasks pass
  either way. Run the unchanged version a few times first: a difference inside that
  spread is no result.
- **Before removing a check, add the failure it was written for** to the tasks.
- **Expect cost to move first.** Compare cost per completed task, not per request.
- **If a cut regresses**, read the transcripts, then re-add the instruction in its
  shortest form rather than restoring the old text.
- **If work looks shallow**, try higher effort before adding an instruction.
- After a model release, sweep effort again. A lower level on the new model often
  matches a higher one on the old.

Asking the model whether it still needs an instruction is not a measurement.

## Checks

Cite these ids in `findings.md` beside the `P`/`D` ids. Each is a judgment, not a
pattern.

| Id | Finding when | Usual fix |
|---|---|---|
| C001 derivable content | a memory file or skill states what the code shows | delete |
| C002 missing check command | no exact test/typecheck/lint command, or no single-test form | add it |
| C003 rule that needs enforcement | a zero-exception rule lives only in prose | hook, deny rule, or CI; say which failure it stops |
| C004 preference that is enforced | a hook or gate for something with ordinary exceptions | delete it, or move it to prose |
| C005 wrong load point | a part-of-the-repo rule or a procedure in an always-loaded file | `paths:` rule, nested CLAUDE.md, or skill |
| C006 stale fact | a named path, command, flag, or skill does not exist | correct from the code; proposed only |
| C007 contradiction | two files that can load together rule differently on one point | quote both; keep the newer by `git blame`; flag if it touches a prohibition or gate |
| C008 retired scaffolding | a row in [Scaffolding to retire](#scaffolding-to-retire) | the row's right column |
| C009 broad approval gate | "ask before anything that affects others" | name the actions and the reason |
| C010 foldable subagent | a specialist none of the keep conditions covers | skill in the main loop, after an eval |
| C011 unread memory file | AGENTS.md beside a CLAUDE.md that does not import it | add the import |
| C012 stale allow rule | an allow rule broad enough to cover an irreversible form of the command | remove or narrow it |
| C013 unprotected check | Claude works unwatched and can edit the tests, hooks, or script that judge it | deny rule plus CODEOWNERS |

C003, C004, C012, and C013 change configuration, not documents. Propose them; the user or the
`update-config` skill applies them after approval.

## Built-in audits

Claude Code ships its own checks, updated with each release. Use them for breadth and
this skill for the approval flow, the per-model text, and the user's own conventions.

| Command | Covers | Since |
|---|---|---|
| `/doctor` | installation, settings, unused extensions, trims for a checked-in CLAUDE.md | — |
| `/doctor prompt-audit [path]` | CLAUDE.md, CLAUDE.local.md, AGENTS.md, rules, skills, commands, subagents, output styles: dated text, missing paths, contradictions | v2.1.283 |
| `/claude-api prompt-audit` | the same audit, for an application's prompts and tool descriptions as well | v2.1.221 |
| `/claude-api harness-audit` | agent-loop **code**: limits, tools, subagents, context management | v2.1.335 |
| `/skill-doctor` | what each skill costs in context and how often it is used | v2.1.252 |

- Both audits propose a report and a diff and apply nothing until asked. They do not
  read settings, hooks, `.env`, or MCP files, so C003, C004, C012, and C013 need this skill.
- `harness-audit` fits a repository that calls the Claude API in its own loop. For a
  repository that only configures Claude Code, `prompt-audit` is the right one.
- Merge their findings into the same `findings.md`, dropping duplicates, so the user
  approves one list.

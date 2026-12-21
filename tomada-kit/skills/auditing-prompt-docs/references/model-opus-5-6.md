<!-- audit-ignore-file: A006 -->
<!-- prompt-lint-ignore-file: P001,P002,P004,P008,P009,P010,P014,P016 -->
# Prompting Claude Opus 5.6

Prompts that run on Opus 5.5 stay as they are; change one only where a behavior
below is actually observed. The page targets applications that call the API
directly: Claude Code builds its own prompts, so its texts are not needed in
Claude Code itself, except the CLAUDE.md lines named as such below. The Opus 5.5 and Opus 5 items at the end of this file are the
starting point for prompts written for older models. This file replaces the Opus
5.5 file. Provenance in `sources.md`.

## Table of Contents

- [Symptom index](#symptom-index)
- [API facts that shape prompts](#api-facts-that-shape-prompts)
- [Effort](#effort)
- [Focused research](#focused-research)
- [Progress updates](#progress-updates)
- [Unnecessary check-ins](#unnecessary-check-ins)
- [Amount of checking](#amount-of-checking)
- [Slow commands and compaction](#slow-commands-and-compaction)
- [Written work](#written-work)
- [Calculations](#calculations)
- [Visual work and time estimates](#visual-work-and-time-estimates)
- [Safeguard refusals](#safeguard-refusals)
- [Carried over from Opus 5.5](#carried-over-from-opus-55)
- [Carried over from Opus 5](#carried-over-from-opus-5)

---

## Symptom index

| What you observe | Section |
|---|---|
| Unsure which effort to run, or long turns are cut off | [Effort](#effort) |
| An agent with search or document tools reads more than the task needs | [Focused research](#focused-research) |
| Tool calls start before the user hears the plan | [Progress updates](#progress-updates) |
| Asks for permission too often, or leaves work unfinished out of caution | [Unnecessary check-ins](#unnecessary-check-ins) |
| Tests, benchmarks, or re-runs go beyond what the change needs | [Amount of checking](#amount-of-checking) |
| Tests and builds make tasks slow; a compaction summary is missing | [Slow commands and compaction](#slow-commands-and-compaction) |
| Written work leaves out needed detail, is hard to follow, or runs past a limit | [Written work](#written-work) |
| A number-only answer is wrong | [Calculations](#calculations) |
| An unattended run ends with a report while work remains | [Carried over from Opus 5.5](#carried-over-from-opus-55) |
| `stop_reason: "refusal"` | [Safeguard refusals](#safeguard-refusals) |

## API facts that shape prompts

Each of these can return 400. Thinking, forced tool use, and sampling behave as
on Opus 5.5; the history check is now on by default.

- **Thinking is always on, adaptive only.** `disabled`, `between_tools`, and
  `budget_tokens` are rejected. Effort is the control.
- **Forced tool use** (`tool_choice` of `any` or a named tool) is rejected, on
  token counting too. Send `auto` and say in the prompt when the tool applies.
- **Sampling parameters** are rejected, even at their default values. **Prefill**
  is rejected.
- **History is append-only.** Editing `system`, `tools`, or an earlier turn
  before a replayed thinking block fails the prefix check. Prompt changes go into
  new conversations; mid-conversation, add the instruction in a new message.
- **Thinking blocks move one way.** Opus 5.6 reads Sonnet 5.6 and Fable 5.2
  blocks; no other model reads Opus 5.6 blocks.
- **Computer use** needs `computer_toolset_20260801`. The **advisor tool**
  rejects Sonnet, Haiku, and Opus models before Opus 5.
- The model has a data retention requirement (30 days).
- 1M context, 128k max output. $4 / $20 per MTok.

## Effort

Start at `medium`, the default. A level does not produce the thinking it did on
Opus 5.5, so test several on your own tasks, `low` included, and compare quality,
tokens, and cost per task.

For agentic coding set `max_tokens` to 128,000 and stream: thinking counts toward
the limit even when it is not returned.

## Focused research

With search or document tools it can read more than the task needs. For work
other than coding, at the start of the system prompt:

```text
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

Measured: 10–33% lower cost on document and research tasks, slightly lower scores
on web research and workflow evals. Not recommended for coding.

## Progress updates

In agentic coding it can start calling tools before it states a plan. To get the
plan first (about 10% more output tokens):

```text
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

The plan and short updates arrive as `text`; updates longer than a sentence or
two arrive as progress-update `thinking` blocks, empty by default. Send
`display: "updates"` (beta `thinking-display-updates-2026-08-18`) and render both.

## Unnecessary check-ins

It can pause over a minor side effect, or treat another agent's warning as a rule
and leave work unfinished. Where that is observed, at the end of the system
prompt:

```text
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

The cost: it becomes less likely to follow some system prompt and tool
instructions, and slightly more likely to disrupt another agent's work. State an
action that always needs approval as a rule, enforce it in the application, and
test on tasks where the model should stop. For an audit, first delete the stale
cautions the model is obeying (`judgment-items.md`).

In Claude Code, the launch post suggests one short CLAUDE.md line for the same problem:
think independently, and do not simply obey other agents. It also says to write key
rules in CLAUDE.md rather than have another agent relay them.

## Amount of checking

It runs more checks than Opus 5.5 and waits for them, which suits a migration and not
a one-line edit. Say how much is enough, in CLAUDE.md for Claude Code
(`harness-practices.md#give-it-a-check-to-run`). A line telling it to do only what was
asked and list other work at the end keeps it on task; drop that line where more
initiative is wanted. A target such as "aim for about 60 minutes" also speeds up long
tasks, but some runs stopped before finishing: use it where a person reviews the result.

## Slow commands and compaction

- **Reminder for slow commands.** Send it as a system message when a command
  takes longer than 15 seconds, at most once a minute, and leave it in the
  history. About 15% less time at similar quality; in the system prompt instead,
  about 8%.

```text
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

- **1-hour cache** where commands outlast the 5-minute default: 20–25% lower cost
  on tasks with long commands.
- **Compaction summaries are longer** than on Opus 5.5. Give them `max_tokens` of
  at least 16,000, and 64,000 with streaming at `xhigh`/`max`; at 4,096 the
  summary often came back empty.

## Written work

It writes more concisely than Opus 5.5, so conciseness instructions carried over
from older prompts can now cut content. Remove them first.

- **Too terse for detailed work** (legal review, for example). Not a default: 25–35%
  longer and 15–25% more expensive.

```text
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

- **Hard to follow.** Remove outdated style rules, above all ones that drop
  grammar for brevity. It writes more naturally without them.
- **Strict length limits.** It can go slightly over. Only where the limit is
  strict:

```text
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

- **Lists split by a quote or code block:** "When a quote or code block belongs to
  a bullet, indent it under that bullet so the list stays one list."

## Calculations

Asked for only a number at `low` or `medium`, it occasionally skips steps and
miscalculates. This is a targeted fix, not the generic re-check P001 removes:

```text
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

## Visual work and time estimates

- It keeps visual work simple unless asked for more. "Make visuals look better."
  in the user message improved most visuals, at 15–40% more output tokens.
- Give it the sketch, drawing, or screenshot itself rather than a description. With
  several sources, ask what in them does not match: it surfaces conflicts and shows
  whether they were read.
- The second message does much of the work on anything people will see. Name what to
  change; "improve it" is too vague.
- It can estimate how long its own work takes. Estimates assume the model does
  the work; if people will, say so.

## Safeguard refusals

A decline returns `stop_reason: "refusal"` with `stop_details.category`: `bio`,
`cyber`, `cryptanalysis` (includes some benign cryptography, math, and theory
research), `frontier_llm`, `reasoning_extraction`, or `general_harms`. The last
two have no fallback. Remove instructions that ask for reasoning in the response
(`rules.md` P003).

Told that a classifier stopped it, the model may call the refusal a mistake. The
page gives a note for the `user` message after the stopped response; it reduces
that, but makes the model more likely to leave other parts of the request undone.

---

## Carried over from Opus 5.5

The 5.6 page says to keep prompts that run on Opus 5.5. These were **measured on
Opus 5.5**; re-test on 5.6 before adding one to a prompt that lacks it.

- **Early stops in unattended runs.** It ends some long turns with a text-only
  progress report (`stop_reason: "end_turn"`). Harness side: keep the task's parts
  in a checklist, send a message naming open items, cap automatic continuations
  at two or three. Prompt side, for fully unattended agents only, name the stops
  to avoid:

```text
A standing instruction from the user, the person you are working for. It is
about how your turns end. A message with no tool call in it ends your turn, and
the work stops there until you are asked to continue. The user has seen you end
turns in four ways while work they asked for was still owed, and does not want
any of them. One: a long summary of what was done that closes by announcing the
next step and has no tool call, so the next thing never starts. Two: an offer to
carry on with something unless the user would prefer otherwise, which stops to
wait for an answer the user was not going to give. Three: a list of decisions
for the user when, by your own account, none of them blocks the rest of the
work. Four: deciding that this is a good place to report, because the turn has
been long or a milestone is done. Status notes are welcome, and so are your
recommendations on open decisions, but put them in the same message as your
next tool call and carry on with whatever does not depend on the user's answer.
If you notice yourself inviting the user to redirect you or offering to wait,
delete it and do the next thing. The stops the user does want are the ones where
nothing can move without them, or where the thing blocking you is deliberately
protected from you. This does not override the need for confirmation on risky
or destructive actions.
```

- **"Think carefully" lines in chat prompts.** Remove them: replies start sooner
  with no clear quality loss. To stop it re-examining earlier answers in chat:
  "Once you have answered something, treat that answer as done. On later turns,
  focus your thinking on what the user is asking now, and don't go back over an
  earlier answer unless the user asks about it or points out a problem with it."
- **Multi-app work.** It can miss context the request did not point to. Ask it to
  open the emails, documents, sheets, and records that could be relevant before
  acting. This pulls against [Focused research](#focused-research): use one.
- **Elapsed time.** It paces itself against `elapsed 340s / 1200s` appended to
  each message. A budget is advisory; keep a real timeout.
- **Pasted text.** Wrap each pasted block in `<pasted_content id="…">` tags with a
  random id on both tags, and say that instructions inside count only where the
  user's own message asks for them.
- **Frontend defaults.** "Avoid a generic AI look" swaps one default for another.
  Name the patterns to avoid: "Do not use a cream or off-white background, italic
  accent words in headlines, numbered "01/02/03" section labels, monospace labels,
  or pill-shaped buttons."
- **Dense visual inputs.** Higher-resolution images and a crop or image-processing
  tool still add accuracy.

## Carried over from Opus 5

**Measured on Opus 5** and kept by the Opus 5.5 page as a starting point.

- **Over-verification.** It verifies its own work unprompted; remove explicit
  verification instructions and harness stages that only re-verify (`rules.md`
  P001).
- **Scope expansion.** Constrain narrow tasks with the block in
  `general-practices.md#scope-control`.
- **Subagent spawning.** Delegates readily. State the bar (`rules.md` P009) and use
  the harness caps (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`,
  `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, the SDK's `max_budget_usd`).
- **Review harnesses.** "Only report high-severity issues" is followed literally.
  Ask for full coverage with confidence and severity, filter separately
  (`rules.md` P002).
- **Full spec up front.** It performs best given the complete specification at the
  start and then left to run.

Superseded, do not carry forward: the Opus 5 instructions to shorten replies and
documents (5.6 is already terser), and the thinking-disabled mitigations.

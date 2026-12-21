<!-- audit-ignore-file: A006 -->
<!-- prompt-lint-ignore-file: P001,P002,P003,P004,P005,P008,P012,P016 -->
# General prompting practices

What holds across current Claude models. The anti-patterns and their rewrites
live in `rules.md`; this file is the positive side — what to write, and the
divergences that decide which model file to open next. Where an instruction belongs in
a Claude Code setup, and which scaffolding to retire, is in `harness-practices.md`.

## Table of Contents

- [Where the models diverge](#where-the-models-diverge)
- [Clarity](#clarity)
- [Examples](#examples)
- [Structure](#structure)
- [Output and formatting](#output-and-formatting)
- [Long context](#long-context)
- [Tool use](#tool-use)
- [Instructions that carry over](#instructions-that-carry-over)
- [Thinking and effort](#thinking-and-effort)
- [Agentic and long-horizon work](#agentic-and-long-horizon-work)
- [Scope control](#scope-control)

---

## Where the models diverge

The single table worth consulting during an audit. Open the per-model file when
the document targets one model specifically.

| Behavior | Fable 5.2 | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
|---|---|---|---|---|
| Length of replies and documents | effort barely changes reply length — prompt for it; final reports need the low-context-reader text | terser than Opus 5.5 — remove inherited conciseness text; add the full-detail text only for work like legal review; can slightly overrun strict limits | reports leave out changes, failures, and assumptions — use the final-report text | not restated; xhigh/max replies get much longer |
| Formatting in chat | not restated (5.1 under-formatted — re-test); follows style rules closely, so hard limits make prose choppy | remove old style rules that drop grammar for brevity; can leave a bullet's quote or code block unindented | follows formatting rules very closely — an inherited anti-Markdown block removes nearly all lists | standard; reasoning-like text can leak into the reply with thinking off or at `low` |
| Progress updates during tool chains | long silent tool chains, no opening line; updates arrive as `thinking` blocks (`display: "updates"`); harness reminder, or ask for an opening line and recap | can start tools before stating a plan — use the plan-first text; may end unattended turns early with a report (measured on Opus 5.5) | many tool calls before it says anything — same plan-first text; longer updates as `thinking` blocks | not restated |
| Initiative and scope | ends turns early at `low`/`medium` — use the finishing-work text; scope follows what the prompt says about code ownership | pauses over minor side effects and treats other agents' warnings as rules — delete stale cautions, then use the check-in text; expands scope on narrow tasks (measured on Opus 5) | asks too many questions, and makes changes or sends messages nobody asked for — two paired texts | stops early and hands back on long agent prompts at `low` — use the keep-working text or raise effort |
| Self-verification | standard; reviews its own work with subagents at `xhigh`/`max` | strong — remove verification instructions (measured on Opus 5); number-only answers at `low`/`medium` need the calculation text | checks less at lower levels — keep a concrete check instruction for code (measured on Sonnet 5.5) | at `low`/`medium` may report code done without a check — keep a concrete check instruction |
| Search and research | not restated (5.1 searched less at `low`) | can read more than the task needs — use the focused-research text, not for coding | can search too long, or stop early on hard-to-find answers — adjust effort, or use the few-searches text | give it today's date; needs a nudge at `low` and with long system prompts; blanket search rules overtrigger |
| Subagent delegation | depends on the harness — readily where prompts invite it; remove standing delegate lines first, then put cost first in the spawn-tool description | delegates readily; cap it (measured on Opus 5) | may launch reviewer subagents at `xhigh`/`max` unprompted (measured on Sonnet 5.5) | not restated; positioned as the narrowly scoped subagent, not the lead |
| Instruction literalism | highest of the four: approval rules, cautions, "never" rules, and style limits are applied as written — name exact actions, write the exception into the rule | high on review-bar wording (measured on Opus 5); treats notes and warnings as rules | high on formatting, but drops format or persona rules when a user pushes — use the rules-hold text | use `high` when strict instruction following matters |
| Thinking | always on, adaptive only; thinks before almost every reply at `high`+; "answer directly" has no effect at `medium`+ | always on, adaptive only; remove "think carefully" and write-out-your-reasoning lines | always on, adaptive only (`between_tools` returns 400); the tested minimal-thinking text works at `low`, at some cost in accuracy | on by default; `disabled` accepted at `high` or below (400 above); asking to answer directly does not stop it; at `xhigh` multi-turn can end with no visible text |
| Effort default | `high`; most of the gain is present at `high`; `medium` for interactive work; re-sweep | `medium`; levels differ from Opus 5.5 — re-sweep, `low` included | `medium` (Sonnet 5.5 was `high`); `low` for cost; `max` last | `medium` (first Haiku with effort); `xhigh`/`max` only for measured gains — compare with Sonnet 5.6 |

Detail: `model-fable-5-2.md`, `model-opus-5-6.md`, `model-sonnet-5-6.md`, `model-haiku-5-5.md`.

## Clarity

Treat the reader as a capable colleague with no context on your norms. Say what
the output should be and what constrains it. The check: hand the prompt to a
person with minimal context on the task — if they would be confused, so is the
model.

Give the reason behind an instruction, not only the instruction. A model that
knows *why* generalizes the rule to cases the rule did not enumerate. "Never use
ellipses" is weaker than "your response is read aloud by a text-to-speech
engine, which cannot pronounce ellipses."

Use sequential numbered steps where order or completeness actually matters, and
prose everywhere else.

Ask for what you want rather than hinting at it. "Can you suggest some changes"
gets suggestions; "Change this function to improve its performance" gets the
edit. Where a document should default to acting, say so once:

```text
By default, implement changes rather than only suggesting them. If the user's
intent is unclear, infer the most useful likely action and proceed, using tools
to discover missing details instead of guessing.
```

Where it should default to advising, invert it explicitly — the model will not
infer the preference.

## Examples

Examples are the most reliable steering lever for format, tone, and structure,
and they beat an equivalent paragraph of rules. Three to five, wrapped in
`<example>` tags inside an `<examples>` container.

Make them relevant (mirroring the real case), diverse (so the model does not
overfit one shape), and structurally marked so they read as examples rather than
instructions. A single complete example — request, correct response, and one
sentence on *why* it is correct — is the standard fix for a behavior that
resists description.

Positive examples outperform prohibitions in every measured case. Reach for a
prohibition only where the wrong action is irreversible.

This holds for the shape of the output. Examples of how to **use a tool** do the
opposite on the Claude 5 generation: they narrow the model to the paths shown. Put
that intent into parameter names, enums, and the tool description
(`harness-practices.md#tools-and-examples`).

## Structure

XML tags separate content types when a prompt mixes instructions, context,
examples, and variable input: `<instructions>`, `<context>`, `<input>`. Use
consistent tag names, and nest where the content has real hierarchy.

This matters most in prompts a parent constructs for a sub-agent, where slices
of a diff or a design doc are pasted in and would otherwise read as instructions.

A role sentence in the system prompt focuses tone and behavior measurably, even
at one sentence.

## Output and formatting

Say what the output should be, not what it should avoid. "Write in flowing prose
paragraphs" works; "do not use markdown" does not.

Match the style of the prompt to the style you want back — a prompt heavy with
markdown pulls markdown into the response.

Where formatting control has to be tight, an XML format indicator is the
strongest lever: "Write the prose sections in `<smoothly_flowing_prose>` tags."

Calibrate length explicitly for anything the model writes to disk. Where files
and reports run long (Opus 5.6 is already terse, so test without this first):

```text
Match the length of written documents to what the task needs: cover the
substance, but do not pad with filler sections, redundant summaries, or
boilerplate.
```

Mathematical output defaults to LaTeX. If the surface cannot render it, say so
and name the substitute notation.

## Long context

Put long documents and data at the **top** of the prompt, above the query,
instructions, and examples. Queries placed at the end measurably improve
response quality on complex multi-document inputs.

Wrap each document in `<document>` with `<source>` and `<document_content>`
subtags.

For long-document tasks, ask the model to pull the relevant quotes into
`<quotes>` tags before doing the work. It focuses the model on the passages that
matter and leaves the rest unattended.

## Tool use

Independent tool calls run in parallel by default. Where you want that at close
to 100%, or want to dial it back, say so explicitly:

```text
If you intend to call multiple tools and there are no dependencies between the
calls, make all of the independent calls in the same response. If some calls
depend on the results of others, run those sequentially. Never use placeholders
or guess missing parameters.
```

Tool definitions do the heavy lifting: a tool that is not triggering usually
needs a clearer description of when and why to use it, not a louder instruction
in the system prompt.

## Instructions that carry over

Instruction files, memory, notes, and messages between agents collect cautions
over time, and the newest models apply them as written — Fable 5.2 most of all.
When a prompt moves to a newer model, expect to delete: cautions whose reason no
longer holds, standing orders to delegate, lines that ask for less thinking, and
hard style limits. Give each surviving absolute rule its scope, its reason, and
its exception inside the rule itself ("get a go-ahead before X", not "never X"
plus a separate line about approvals). Approval rules name the exact actions
they cover. Detail: `model-fable-5-2.md#caution-that-piles-up`.

Prompt changes go into new conversations. On current models, changing `system`,
`tools`, or an earlier message mid-conversation invalidates the thinking blocks
after it; put a mid-conversation change in the newest turn instead.

## Thinking and effort

Adaptive thinking is the current mode: the model decides how much to think based
on the `effort` setting and the complexity of the query. Manual budgets are
removed (see `rules.md` P010).

`effort` is the primary control for the intelligence / latency / cost tradeoff,
and it is the first lever to reach for before prompting around a behavior. Effort
level names do not correspond to the same amount of thinking across models, so
re-run a sweep on your own evals after a model change.

Thinking depth is also promptable in both directions. To reduce it:

```text
Thinking adds latency and should only be used when it will meaningfully improve
answer quality — typically for problems that require multistep reasoning. When
in doubt, respond directly.
```

Lowering effort comes first on every current model. On Haiku 5.5 asking to think
less does not reliably reduce thinking, and on Fable 5.2 it has no effect at
`medium` and above — lower the effort and delete the line (`rules.md` P016). On
Sonnet 5.6 a tested text does cut thinking further at `low`
(`model-sonnet-5-6.md#reducing-thinking`).

To improve use of it after tool calls: "After receiving tool results, reflect on
their quality and determine the best next step before proceeding."

Prefer a general instruction ("think thoroughly about the tradeoffs") over a
hand-written step-by-step reasoning plan. Model reasoning routinely exceeds what
a human would prescribe, and the prescription caps it.

## Agentic and long-horizon work

State the context-window contract. Without it a model may wrap up early as it
senses the limit approaching:

```text
Your context window will be automatically compacted as it approaches its limit,
so you can continue working from where you left off. Do not stop early due to
token budget concerns. As you approach the limit, save your progress and state
before the context refreshes.
```

Structured state (test results, task status) belongs in JSON; progress notes
belong in freeform text; git is the checkpoint mechanism. Ask for incremental
progress rather than everything at once.

For research, define what a successful answer looks like, ask for competing
hypotheses with tracked confidence, and have the model persist notes to a file.

For risky actions, describe the reversibility test rather than enumerating
commands:

```text
Consider the reversibility and impact of your actions. Local reversible actions
— editing files, running tests — proceed. For actions that are hard to reverse,
affect shared systems, or could be destructive, ask first. Do not use
destructive actions as a shortcut around an obstacle.
```

## Scope control

Current models expand scope unprompted: extra files, unrequested refactors,
abstractions for hypothetical requirements. For narrow work, constrain it
explicitly:

```text
Deliver what was asked, at the scope intended. Make routine judgment calls
yourself, and check in only when different readings would lead to materially
different work. If the request seems mistaken or a better approach exists, say
so in a sentence and continue as asked rather than quietly narrowing, widening,
or transforming it. Finish the whole task, and stop short of actions clearly
beyond what was asked.
```

The same instinct shows up in code as over-engineering — extra error handling,
defensive validation for impossible states, helpers for one-time operations.
Name the specific dimensions (scope, documentation, defensive coding,
abstractions) rather than asking for "simple code".

For tasks with tests, say that tests verify the solution rather than define it,
and that hardcoding to the test cases is not a solution.

For grounded answers about a codebase: "Never speculate about code you have not
opened. If the user references a specific file, read it before answering."

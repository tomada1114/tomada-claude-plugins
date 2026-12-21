---
name: auditing-prompt-docs
description: >-
  Audit and fix prompt-bearing documents — SKILL.md, CLAUDE.md, AGENTS.md, agent and
  command definitions, reference files, whole repositories — against Anthropic's
  published prompting guidance for current Claude models, proposing edits for approval
  before writing anything. Also answers how to prompt a specific model (Claude Opus 5.6,
  Sonnet 5.6, Fable 5.2, Haiku 5.5) and how to set up the Claude Code harness for current
  models: what goes in CLAUDE.md, a rule, a skill, or a hook, and which old scaffolding to
  retire. Use when reviewing or slimming an instruction file, when instructions are
  ignored or fire too often, when migrating a prompt or harness to a newer model, or
  when refreshing this guidance after a model release.
allowed-tools: Bash(python3 ${CLAUDE_SKILL_DIR}/scripts/lint_prompt_doc.py:*)
---

# Auditing prompt docs

The published guidance lives in `references/` and a linter finds the phrasings
that measurably hurt; memory of prompting advice predates the current models.

## Contract

**Input:** free-form. Either a question about prompting a model, or one or more
targets to audit (a file, a directory, a repository, a skill name). With no
target named for an audit request, ask which one.

**Output:** for a question, an answer grounded in the reference files. For an
audit, a proposal at
`${AGENT_SKILL_STATE_DIR:-$HOME/.local/state/agent-skills}/auditing-prompt-docs/<target-slug>/findings.md`,
then edits to the target — only after the user approves them.

## Path A: answer a prompting question

Read [references/general-practices.md](references/general-practices.md) first; it holds the cross-model practices
and the table of where the models diverge. Open the file for the model in
question when the answer turns on that model's behavior, and
[references/harness-practices.md](references/harness-practices.md) when it is about CLAUDE.md, rules,
hooks, skills, subagents, or how to give an agent a check. Answer from those files
rather than from memory, and say which model a claim is measured on — guidance
for one model is not automatically true of another.

## Path B: audit documents

### 1. Scan

```bash
python3 ${CLAUDE_SKILL_DIR}/scripts/lint_prompt_doc.py <target...> --json
```

Directories are walked for SKILL.md, CLAUDE.md, AGENTS.md, and `*.md` under
`agents/`, `commands/`, and `references/`. Any other document has to be passed
as an explicit file path. Exit code 1 means findings, 2 means bad invocation.

[references/rules.md](references/rules.md) holds the rationale and the rewrite for every rule id.
Read the entry before proposing a change; the linter's one-line `fix` is a
label, not the treatment.

### 2. Read for what the linter cannot see

The mechanical findings are the smaller half. Read each document for the
items in [references/judgment-items.md](references/judgment-items.md) — above all,
instructions that restate behavior the model already has, which are the most
common defect and always a deletion.

When the target is a memory file, a repository, or an agent setup, first ask whether
each line belongs there at all: run the checks C001–C013 in
[references/harness-practices.md](references/harness-practices.md#checks), and hold every deletion
against its [What stays](references/harness-practices.md#what-stays) list. For a whole
repository, offer to merge the report of Claude Code's own `/doctor prompt-audit` as
well (`#built-in-audits`); one approval list, no duplicates.

Expect the proposal to remove more than it adds. Length is a recurring cost:
every line of a memory file or a skill body is re-read on each run.

Above ten documents, split this reading across parallel workers where the
environment supports it (one `architect` worker per group of documents, at most
four; otherwise read them in sequence). Give each worker the document paths, the
linter output for them, and the reference files that apply, and ask for findings in the
same shape as the linter's — file, line, what is wrong, proposed replacement.

Suppress a false positive rather than contorting the text around it: a document
whose subject *is* prompting will quote anti-patterns legitimately. Add
`<!-- prompt-lint-ignore-file: P002,P003 -->` near the top, or
`<!-- prompt-lint-ignore: P004 -->` on or directly above the line.

### 3. Propose

Write `findings.md` to the output path: one section per document, each item
giving `file:line`, the rule or check id where one applies, the current text, the
replacement, and one line on why. A rule that moves to a hook or deny rule names the
failure it stops and is a settings change, listed apart from the document edits. Rank by whether the item degrades output,
costs context for nothing, or is cosmetic. Deletions state what is being deleted
and why the model no longer needs it.

Present the list and wait for the user to say which items to apply. **Do not
edit any target document before that answer.**

### 4. Apply

Apply the approved items only, then re-run the scan. Findings the user declined
stay declined — record them in `findings.md` rather than raising them again.

## Scope boundary

This skill covers what a document *says* and whether a line belongs in it. For a skill's structure — frontmatter
validity, size and link integrity, script conventions, agent neutrality — use
the `creating-agent-skills` skill, whose validators cover that ground. The two
compose: run its structural pass, this skill's wording pass.

## Resources

- [references/general-practices.md](references/general-practices.md) — cross-model practices and the divergence
  table. Read first on any question or audit.
- [references/rules.md](references/rules.md) — every linter rule with its rationale and rewrite. Read
  before proposing changes.
- [references/judgment-items.md](references/judgment-items.md) — the defects no pattern can catch. Read
  on every audit.
- [references/harness-practices.md](references/harness-practices.md) — Claude Code setups: what to
  enforce with hooks and deny rules, what a memory file holds, scaffolding to retire,
  checks to give an agent, when to fold subagents, what never to cut, how to remove
  parts safely, and the built-in audit commands. Read when the target is a memory
  file, a repository, or an agent setup.
- [references/model-fable-5-2.md](references/model-fable-5-2.md) — Claude Fable 5.2 and Mythos 5.2: effort,
  early stopping, approvals, code ownership, progress updates, subagents, caution
  that piles up, instructions carried over from earlier models, final reports.
- [references/model-opus-5-6.md](references/model-opus-5-6.md) — Claude Opus 5.6: effort, focused research,
  plan-first updates, unnecessary check-ins, slow commands, written work,
  calculations, plus carried-over Opus 5.5 and Opus 5 items (early stops in
  unattended runs, over-verification).
- [references/model-sonnet-5-6.md](references/model-sonnet-5-6.md) — Claude Sonnet 5.6: API changes from
  Sonnet 5.5, effort, reducing thinking, questions and unrequested changes, web
  research, final reports, compaction, system prompt rules, plus carried-over
  Sonnet 5.5 and Sonnet 5 items (JSON on reasoning tasks, coding verification).
- [references/model-haiku-5-5.md](references/model-haiku-5-5.md) — Claude Haiku 5.5: API changes from
  Haiku 4.5, effort (first Haiku with it), the empty reply at `xhigh`, search
  nudges, JSON with your own tools, early stopping, coding verification,
  tiered pricing above 100k tokens.
- [references/sources.md](references/sources.md) — which source page and model version each reference
  was collected from, and the refresh procedure to run after a model release.
- `scripts/lint_prompt_doc.py` — run it; do not read it. `--json` for parsing,
  `--list-rules` for the catalog, `--ignore` and `--min-severity` to narrow.
  Standard library only.
- `scripts/tests/test_lint_prompt_doc.py` — `python3 -m unittest discover -s
  scripts/tests -p 'test_*.py'` from the skill directory.

## Maintenance

The per-model files describe models that ship on their own schedule, so they go
stale. [references/sources.md](references/sources.md) records what each file was collected from and the
steps to refresh it; the user decides when to run them.

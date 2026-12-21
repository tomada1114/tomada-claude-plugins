# Provenance and refresh

What the knowledge in this skill was collected from, and how to bring it
forward when a new model ships. The dates below are data, not instructions —
they tell a reader how far the per-model files can be trusted.

## Collected knowledge

| Reference file | Source page | Model versions covered | Collected |
|---|---|---|---|
| `general-practices.md`, `rules.md` | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | cross-model reference for the current generation | 2026-11-10 (model table and the 5.6 mentions re-checked 2026-12-21) |
| `general-practices.md` | [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) | — | 2026-09-05 |
| `model-fable-5-2.md` | [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2); API facts and pricing from [What's new in Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2); "Fable 5.1 items not restated" section from [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) (collected 2026-09-05) | Claude Fable 5.2, Claude Mythos 5.2 | 2026-11-10 |
| `model-opus-5-6.md` | [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6); API facts from [What's new in Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) and the [Opus 5.6 migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide); "Carried over" sections from [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (collected 2026-09-22) and [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) | Claude Opus 5.6 | 2026-12-21 |
| `model-haiku-5-5.md` | [Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5); API changes from [What's new in Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5) and the [Haiku 5.5 migration guide](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide); tiered pricing from [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) | Claude Haiku 5.5 | 2026-10-08 (re-checked against the page 2026-11-10, no change) |
| `model-sonnet-5-6.md` | [Prompting Claude Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6); API changes from [What's new in Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6) and the [Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide); "Carried over" sections from [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) (collected 2026-09-28) and [Prompting Claude Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) (collected 2026-09-05) | Claude Sonnet 5.6 | 2026-12-21 |

Models named in the best-practices reference at collection time, so a model
absent from this list is newer than the files: Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5,
Mythos 5, Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6, Sonnet 5.6, Sonnet 5.5, Sonnet 5, Sonnet 4.6,
Haiku 5.5, Haiku 4.5.

## Refreshing after a model release

The user triggers this; the skill does not check for new releases on its own.

1. Fetch the best-practices reference above. Its model-specific guidance table
   lists one page per current model — that table is the authority on which
   per-model files should exist.
2. Fetch the per-model page for each model this skill tracks, plus any page the
   table lists that has no `model-<name>.md` file yet.
3. Rewrite the affected `model-*.md` files. Replace rather than append: a
   per-model file describes one model's current behavior, and stacking
   generations makes it unreadable.
4. Update the divergence table in `general-practices.md#where-the-models-diverge`
   and the row set in the table above.
5. Review `rules.md` against the new pages. A rule survives only while the
   behavior it guards against is still real; a behavior that reversed (a model
   that now under-formats where its predecessor over-formatted) usually means
   the rule's *fix* text changes, not the rule's existence.
6. When a rule's detection changes, update `scripts/lint_prompt_doc.py` and its
   test in the same change, then run the suite from the skill directory.
7. Retire a model file when its model leaves the best-practices reference's
   model table. Delete it and its row rather than keeping it as history.
   Within a model family, the skill tracks only the newest model the user runs:
   when a successor ships, replace the file and carry forward, in a clearly
   labelled section, only the predecessor items the new page says still apply.

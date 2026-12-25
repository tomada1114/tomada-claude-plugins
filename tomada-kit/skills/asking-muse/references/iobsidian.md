# Requests that involve the iobsidian vault

The vault is `~/ghq/github.com/tomada1114/iobsidian` on this Mac. Paths below are relative to its root. Follow the vault's `AGENTS.md` when you change anything there, even when you started in another project.

Muse keeps its own clone (`~/workspace/iobsidian-clone`, Linux). It reads skills and files there directly, and commits and pushes its own changes to the vault without asking (tomada's standing OK). Which jobs Muse owns is the table 「担当」 in the vault's `AGENTS.md`; how the environments differ is in `.agents/environments.md`.

## Where some requests go first

| tomada wants | Route |
|---|---|
| A new Space, or a change, fix or review of an existing one | Design it with the vault's `muse-space-designing`; it decides what each round sends, and this skill sends it |
| An X figure carried by its picture (a scene, people, things) | Muse's `x-infographic`, asked from `tomada-x-post` as its `references/media.md` says: draft first, generation after tomada's OK, then a check here before tomada sees the image. Figures that organise information are `figure-designing` |
| Anything else on X | Not Muse. Use the vault's X skills |

## Hand over files by path

Commit only your own files (other sessions edit the same tree), then run `git push` alone. Give Muse the vault-relative paths and the commit hash, so it can pull and check it read that version, and list exactly which files to read. Take the hash after the push succeeds: a `git pull --rebase` changes it.

When a decision changes both the vault and Muse, change the vault first and point Muse at it. When Muse says it wrote a vault file, pull and read that file.

## Moving work to Muse

tomada may move a vault skill or a chore to Muse, partly or entirely. Settle the depth first:

| Depth | Muse side | Vault side |
|---|---|---|
| Muse uses the vault skill | Nothing to copy: Muse reads `.claude/skills/<name>/SKILL.md` in its clone. If it must be found automatically, Muse makes a thin wrapper in its `custom-skills` that updates the clone and reads the vault skill at run time (as `work_desk_entry` does for `work-desk`) | The skill is written neutrally (`.agents/environments.md`) |
| Muse owns it, vault keeps the data | A Muse skill with the procedure; it reads and writes the data in its clone | The procedure is removed from the vault skill; the data files stay |
| Moved entirely | Muse holds the procedure and the data (its files or a connected app) | The skill and its data are archived, references removed |

Muse writes to the vault following 「同期」 in `work/AGENTS.md`, so a move where Muse writes on its own schedule needs no separate OK for the push.

Then:

1. Read the vault skill and its data. Write a short spec of what Muse needs: the job, the inputs, the rules that must hold every time, what not to do. Leave out what Muse already does by itself.
2. Commit and push the spec (for example in the errand's case folder in `work/`), and ask Muse to set itself up from it and to report what it set up, with a dry run if one is possible. Where it lives, a side chat or not, a cron or not is Muse's call; a new cron still needs tomada's approval.
3. Only after Muse's side works, change the vault side: for an entire move, `git mv` the skill to `.claude/archive/`, move its data to `Archives/` when the vault no longer uses it, and remove every reference (grep the skill name across `.claude/`, `AGENTS.md`, `.agents/`, `Makefile` and `work/`), including the skill's allow entries in `.claude/settings.local.json`.

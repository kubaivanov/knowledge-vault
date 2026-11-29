<div align="center">

<img src="assets/logo.svg" alt="Knowledge vault" width="112">

# Knowledge vault

**A plain-folder knowledge system for one person and their agents.**
Sources go in, claims come out — and a checker tells the truth about both.

[![License: MIT](https://img.shields.io/badge/license-MIT-1d4ed8)](LICENSE) [![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab?logo=python&logoColor=white)](https://www.python.org) [![Deps](https://img.shields.io/badge/deps-stdlib%20only-2f9e44)](#the-checker) [![Obsidian](https://img.shields.io/badge/obsidian-optional-7c3aed)](https://obsidian.md)

</div>

---

Markdown files in folders, a frontmatter contract, and one script that fails when the
vault stops matching it. No plugins, no database, no service to keep alive. Obsidian is
a pleasant way to read it, not a requirement — and [memo](https://github.com/kubaivanov/memo)
makes the same files queryable by your agents.

```text
inbox/  ─7 days─▶  sources/  →  ideas/  →  output
```

Anything unsorted gets seven days to become a card. A card becomes a claim in your
own words. A claim becomes something you actually shipped.

## The three failures this is shaped around

Every note system dies the same way. This one is built against the specific deaths:

1. **The card becomes a link you re-read.** Without a summary in your own words,
   coming back costs the same 15 minutes as the first time.
2. **Nothing ever comes out.** Digests pile up and the reason you saved anything — a
   post, a workshop, an answer for a client — never happens.
3. **Your agents start over.** Every new session re-reads the internet, because
   nothing tells it what you already know and what you already decided.

So the vault stays small on purpose, keeps one file per source, and makes the second
half of the pipeline — the part that produces ideas — visible enough to be
embarrassing when it is empty.

## Quick start

```bash
# 1. the vault is a git repo from the first minute
git clone <this-repo> ~/0-KNOWLEDGE
cd ~/0-KNOWLEDGE

# 2. read the two example notes in examples/, then delete them
cat examples/*.md

# 3. check the shape — this is the only command you need to remember
bin/vault-check
```

Then open the folder in Obsidian (core **Templates** plugin pointed at `templates/`) and
write your first card:

1. A router in `topics/` from `templates/topic.md` — no card may point at a topic that
   has no router.
2. The card itself in `sources/` from `templates/source-article.md`.
3. `bin/vault-check` again, then commit.

## How a card is written

`SCHEMA.md` is the contract: every field, every allowed value, every naming rule, and
what the checker fails on. The rules that do the actual work:

- `type` first, always `source`, `idea` or `topic`.
- Dates `YYYY-MM-DD`; internal links quoted wikilinks — `topics: ["[[ppc]]"]`.
- One source, one file: `<author>--<slug>--<YYYY-MM-DD>.md`.
- The body is yours. Foreign text lives in `attachments/`, linked from the card.
- `summary` is one sentence and becomes required the moment a card is no longer `new`.
- `status: used` requires `outputs`. No output, not used.
- A property exists only if something reads it — a field nobody reads is wrong within
  a month.

## The weekly review

Fifteen minutes, once a week. The checker output *is* the agenda:

```text
$ bin/vault-check

Pipeline
  sources   41   new 3, read 36, used 2
  ideas      6   seed 4, shaped 2
  inbox      2   oldest 19 days
  topics    27   5 empty
  output     2 of 41 cards name what they produced

Next
  - process 3 new card(s): summary, topics, or delete
  - clear inbox: 2 note(s), oldest 19 days
  - review 5 empty router(s)
```

Then open `views/vault.base` in Obsidian and work the three lists that matter:
**Unprocessed** (the 7-day clock), **No output yet**, and **Ideas** by stage.

This is the part most note systems skip. A rule with no ritual decays in a month, and a
vault you never visit is a folder.

## What is in the box

| Path | What it is | What it is not |
| --- | --- | --- |
| `inbox/` | anything unsorted, awaiting a decision | a place where things live |
| `sources/` | one file = one source, flat, no subfolders | several sources in one file |
| `topics/` | one router per topic used in `topics` values | digests, collections of links |
| `ideas/` | your own atomic claims, in your own words | summaries of someone else's text |
| `attachments/` | transcripts, PDFs, screenshots | notes |
| `templates/` | Obsidian templates for card, idea, router | content |
| `views/vault.base` | four views over the vault | a second source of truth |
| `examples/` | one finished card, one idea — delete when you start | your real data |
| `assets/` | logo and icon exports | anything you have to read |
| `SCHEMA.md` | the contract everything else follows | documentation to skim once |
| `bin/vault-check` | the linter, Python 3, no dependencies | a service or a daemon |

`topics/` is deliberately not `sources/ai-search/`. Nobody browses a third level of
folders; sorting is done by the `topics` property and the views, never by nesting — the
argument for that is kepano's, [credited below](#credits).

## For agents

`AGENTS.md` is the agent contract: where a request lands, what an agent may write, and
what it must not touch. It is the reason a bot can drop a transcript into the vault at
2 a.m. without destroying it.

The short version for any agent:

- New material in your own words goes to `sources/`; raw text goes to `attachments/`.
- A card is never saved without its `topics` and their routers.
- Do not rename, restructure or bulk-edit without being asked.
- `status: used` only with the output that proves it.
- Run `bin/vault-check` after writing and report what it says.
- Mark what you do not know as *to be filled in*. Never invent a number.

**Optional acceleration.** The same frontmatter also feeds [memo](#pair-it-with-memo), which
turns the vault into one field brief per call. Nothing in this repo requires it.

## Pair it with memo

[memo](https://github.com/kubaivanov/memo) is the companion tool: a local journal that
compresses itself, and a knowledge half that reads **this** vault. There is no second
database and no extra metadata — memo parses the same frontmatter, so a card written for
yourself is already a card an agent can query.

```bash
git clone https://github.com/kubaivanov/memo.git && cd memo
export PATH="$PWD/bin:$PATH"

# point the knowledge half at the vault once; or pass --dir / KNOWLEDGE_DIR per call
mkdir -p ~/.config/memo
printf '{\n  "knowledge_dir": "%s"\n}\n' "$HOME/0-KNOWLEDGE" > ~/.config/memo/config.json
```

| Command | What it answers |
| --- | --- |
| `memo knowledge wake ppc ai-search` | *What does my field know?* — one brief from the frontmatter: what is fresh, what is read, which routers exist |
| `memo knowledge recall "budget pacing"` | *What do I have on this?* — cards by word, with `--topic` and `--status` filters |
| `memo knowledge recall --semantic "why pacing slips"` | the same by meaning; builds a chunk index per paragraph |
| `memo knowledge show <card>` | one card, metadata and body, without the YAML |

```text
$ memo knowledge wake ppc ai-search
Knowledge: ~/0-KNOWLEDGE
22 sources, 4 ideas, 2 in inbox. Field: ppc, ai-search — 13 source(s) match.
Fresh (new): 0
Ready to use (read): 13
- ondrej-aust--drtiva-vetsina-citaci-ai-miri-mimo-weby-znacek-pro-pr-zustav--2026-11-24 (2026-11-25) [cz, marketing, ai-search, brand]
- mateusz-makosiewicz--ai-sentiment-analysis-for-brands-how-to-track-and-improve-wh--2026-11-25 (2026-11-25) [ai-search, brand, seo]
- kevin-indig--denominaitor--2026-11-23 (2026-11-25) [ai-search, brand, measurement]
Routers: topics/ppc.md, topics/ai-search.md
You are briefed.
```

The point is the loop, not the tool: an agent that starts with `memo knowledge wake` reads
what the team already collected instead of the internet, and `memo memory note` keeps the
half that is not a source — decisions, changes, blockers — next to its work.

## Why a repo and not a folder

This layout ran as a private vault for a year before it became a template. Auditing it
found the four things that were actually broken, and each one is answered here:

| What the audit found | What this repo does about it |
| --- | --- |
| The vault had a `.gitignore` and no `.git` — no backup, no history. | The vault *is* a repo from step one, and the weekly review ends in a commit. |
| The rules lived in four places (README, agent file, templates, search parser) and had already drifted — a template that never emitted `topics`, a property nothing read. | One contract, `SCHEMA.md`, that prose, templates and the checker all follow. Drift becomes a failing check instead of a slow rot. |
| 22 cards read, 0 ideas written, 2 notes in the inbox for 19 days, 5 empty routers — nobody noticed, because nothing measured it. | `bin/vault-check` prints those numbers every week, with the next action attached. |
| `status: used` was a matter of memory, so "I read it" quietly became "I used it". | Used means `outputs` is non-empty. The checker rejects the rest. |

## What is deliberately absent

- **Subfolders per topic** — sorting by property beats sorting by path.
- **Dataview, JS plugins, sync services** — a vault that needs a plugin to be read is a
  vault you will lose.
- **Zettelkasten IDs** — the slug is the identity; dated filenames sort themselves.
- **A second brain** — the goal is a small library you actually use, not a complete
  record of everything you have ever seen.
- **Automatic capture** — saving is cheap, deciding is the work. Automating capture only
  makes the inbox longer.

## The checker

`bin/vault-check` reads the vault, parses the frontmatter, and reports:

```bash
bin/vault-check          # the vault this script lives in
bin/vault-check <dir>    # any other vault
```

Errors fail the run (exit 1): a missing required field, a value outside the allowed set,
a broken date, a topic without a router, `used` without an output, a duplicated URL, a
filename that breaks the naming rule. Warnings do not: unknown properties, empty
routers, an idea pointing at a card that no longer exists, cards read 30 days ago with
no output, notes sitting in the inbox for more than 7 days.

Python 3.9+ standard library only — the same constraint as the rest of the setup, so
there is nothing to install and nothing to keep in sync.

## Credits

The flat-folder principle — few folders, no nested subfolders for organisation, links and
properties doing the sorting, `YYYY-MM-DD` dates everywhere, Bases as the way to look at
a category — comes from **Steph Ango (kepano)**, Obsidian's CEO, in
[How I use Obsidian](https://stephango.com/vault) and his
[vault template](https://github.com/kepano/kepano-obsidian). That write-up is the reason
this vault is a folder of files instead of an app, and why there is no `sources/ai-search/`
anywhere in it.

What this repo does on top of it: folders split by *type* rather than everything sitting in
the root, frontmatter written down as a contract (`SCHEMA.md`), and a checker that enforces
it — because what kept failing in practice was not the note-taking, it was the upkeep.

## License

[MIT](LICENSE) © 2026 Jakub Ivanov.

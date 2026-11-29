# Knowledge vault

A plain-folder knowledge system for one person and their agents. Sources go in,
claims come out, and the whole thing is Markdown you can read with `ls`.

```text
inbox/  →  sources/  →  ideas/  →  output
(7 days)   (one card    (a claim    (a post, a workshop,
           per source)   you defend) a client answer)
```

No plugins, no database, no dependencies. Obsidian is a nice way to read it, not a
requirement.

## The problem this solves

You save an article, a video, a podcast. Three things then go wrong quietly:

1. **The card becomes a link you re-read.** Without a summary in your own words,
   coming back costs the same 15 minutes as the first time.
2. **Nothing ever comes out.** Digests pile up, and the reason you saved anything —
   a post, a workshop, a client answer — never happens.
3. **Your agents start over.** Every new session re-reads the internet because
   nothing tells it what you already know and what you already decided.

This vault is shaped around those three failures rather than around tidiness. It
keeps the number of folders small, keeps one file per source, and makes the second
half of the pipeline — the part that produces ideas — visible enough to be
embarrassing when it is empty.

## Quick start

```bash
# 1. get the vault
git clone <this-repo> ~/0-KNOWLEDGE
cd ~/0-KNOWLEDGE

# 2. open it in Obsidian ("Open folder as vault"), then point the
#    core Templates plugin at templates/

# 3. write your first card from templates/source-article.md and drop it in sources/
#    create its router from templates/topic.md in topics/ first

# 4. check the shape
bin/vault-check

# 5. commit
git add -A && git commit -m "vault: first cards"
```

`bin/vault-check` is the only thing to run. It needs Python 3 and nothing else.

## Structure

| Folder | What belongs there | What does not |
| --- | --- | --- |
| `inbox/` | anything unsorted, awaiting a decision | things sitting there for months |
| `sources/` | one file = one source, flat, no subfolders | several sources in one file |
| `topics/` | one router per topic used in `topics` values | digests, collections of links |
| `ideas/` | your own atomic claims, in your own words | summaries of someone else's text |
| `attachments/` | transcripts, PDFs, screenshots | notes |
| `templates/` | Obsidian templates | content |
| `views/` | `vault.base` — one file, four views | — |
| `examples/` | one finished card, one idea — delete when you start | your real data |

`topics/` is deliberately not `sources/ai-search/`. Nobody browses a third level of
folders; sorting is done by the `topics` property and the views, not by nesting.

## How a note is written

`SCHEMA.md` is the contract: every field, every allowed value, every naming rule,
and what the checker fails on. In short:

- `type` first, always `source`, `idea` or `topic`.
- Dates are `YYYY-MM-DD`; internal links are quoted wikilinks, `"[[ppc]]"`.
- One source, one file, named `<author>--<slug>--<YYYY-MM-DD>.md`.
- The body is yours. Foreign text lives in `attachments/`, linked from the card.
- `topics` values must have a router in `topics/`.
- `status: used` needs an `outputs` link. No output, not used.
- A property exists only if something reads it.

## The weekly review (15 minutes)

```bash
bin/vault-check
```

The output is the agenda, in this order:

```text
Pipeline
  sources   41   new 3, read 36, used 2
  ideas      6   seed 4, shaped 2
  inbox      2   oldest 19 days
  topics    27   5 empty
  output     2 of 41 read cards name what they produced

Next
  - process 3 new card(s): summary, topics, or delete
  - clear inbox: 2 note(s), oldest 19 days
  - review 5 empty router(s)
```

Then open `views/vault.base` and work the three lists that matter: *Unprocessed*
(the 7-day clock), *No output yet*, and *Ideas* by stage.

This is the part most note systems skip. A rule with no ritual decays in a month,
and a vault you do not visit is a folder.

## For agents

`AGENTS.md` is the agent contract: where a request lands, what an agent may write,
and what it must not touch. It is the reason a bot can drop a transcript into this
vault at 2 a.m. without destroying it.

The short version for any agent:

- New material in your own words goes to `sources/`; raw text goes to
  `attachments/`.
- Do not rename, restructure or bulk-edit without being asked.
- `status: used` only with the output that proves it.
- Run `bin/vault-check` after writing and report what it says.
- Mark what you do not know as *to be filled in*. Never invent a number.

**Optional acceleration.** If the vault is wired to [memo](https://github.com/kubaivanov/memo),
`memo knowledge wake <topics>` prints a field brief from the frontmatter — what is
fresh, what is read, which routers exist — and `memo knowledge recall` searches the
cards. The vault works without it; memo makes the same data readable in one call.

## Why a repo and not a folder

This layout ran as a private vault for a year before it became a template. Auditing
it found the four things that were actually broken, and each one is answered here:

| What the audit found | What this repo does about it |
| --- | --- |
| The vault had a `.gitignore` and no `.git`: no backup, no history. | The vault *is* a repo from step one, and the weekly review ends in a commit. |
| The rules lived in four places (README, agent file, templates, search parser) and had already drifted — a template that never emitted `topics`, a property nothing read. | One contract, `SCHEMA.md`, that templates, prose and the checker all follow. Drift becomes a failing check instead of a slow rot. |
| 22 cards read, 0 ideas written, 2 notes in the inbox for 19 days, 5 empty routers. Nobody noticed, because nothing measured it. | `bin/vault-check` prints those numbers every week, with the next action attached. |
| `status: used` was a matter of memory, so "I read it" quietly became "I used it". | Used means `outputs` is non-empty. The checker rejects the rest. |

## What is deliberately absent

- **Subfolders per topic** — sorting by property beats sorting by path.
- **Dataview, JS plugins, sync services** — a vault that needs a plugin to be read
  is a vault you will lose.
- **Zettelkasten IDs** — the slug is the identity; dated filenames sort themselves.
- **A second brain** — the goal is a small library you actually use, not a complete
  record of everything you have ever seen.
- **Automatic capture** — saving is cheap, deciding is the work. Automating capture
  only makes the inbox longer.

## License

Not decided yet.

# AGENTS.md — knowledge vault

This vault is written by one person and their agents. Conventions, fields and naming
are owned by `SCHEMA.md`; `README.md` explains the flow. This file only routes.

## Where a request lands

| Request | Output |
| --- | --- |
| "Save this article / video / podcast" | a card in `sources/` from `templates/source-*.md`; transcript or PDF into `attachments/` |
| "What do I have on topic X?" | read `topics/X.md`, then the cards whose `topics` property carries `"[[X]]"` |
| "Read this and summarise it" | a card in `sources/` in your own words — never a pasted article |
| "Turn this into a post / workshop" | read `sources/` and `ideas/`, write the output outside the vault, then link it from `outputs` on the cards used |
| "I had a thought about…" | a note in `ideas/` with the claim in the title |
| Unsorted, unclear | `inbox/`, so it has somewhere to land |

## Writing rules

- One source = one file. Never merge two sources into one card.
- A new card is never saved without its `topics`: every value needs a router in
  `topics/`. If the router is missing, create it from `templates/topic.md` in the
  same change — a card pointing at a missing router is a dead end.
- The body is the owner's text. Foreign text belongs in `attachments/` and is
  linked from the card, never pasted into it.
- `summary` is one sentence, in the owner's voice, and is required as soon as the
  card moves past `status: new`.
- Set `status` to what is true: `new` on saving, `read` when the digest exists,
  `used` only with the output named in `outputs`. Never promote without evidence.
- Do not change existing notes without a request. Fill in empty sections; do not
  rewrite someone's argument.
- Do not paraphrase numbers, quotes or claims beyond recognition. Articles are
  cited by paragraph or section, videos and podcasts with a timestamp.
- Filenames: `<author>--<slug>--<YYYY-MM-DD>.md`, lowercase, no diacritics. Do not
  rename files for style.
- Anything the request does not support is marked *to be filled in*. Never invent
  a number, a date or a quotation.

## What not to do

- No mass renames, folder restructuring, migrations or bulk frontmatter rewrites
  without an explicit request.
- No plugins, dependencies or sync services added silently.
- `attachments/` is read-only apart from adding files.
- Do not turn a router into a digest; routers navigate, `sources/` holds content.
- Client names, budgets, campaign results and anything under NDA do not go into
  this vault at all — they belong to the project that owns them.

## After writing

```bash
bin/vault-check
```

Fix errors before reporting done. Warnings are the owner's decision, not yours —
mention the ones your change caused, ignore the rest.

## Language

Structure, fields and filenames in English; body text in the vault's own language
(see `SCHEMA.md`). Never mix two body languages in one vault.

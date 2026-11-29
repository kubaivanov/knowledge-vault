# SCHEMA.md — the note contract

Every rule about frontmatter, naming and lifecycle lives here. `README.md` explains
where notes go and why; the templates in `templates/` produce notes that satisfy this
file; `bin/vault-check` enforces it.

If a rule exists somewhere else and disagrees with this page, this page wins.

## Universal rules

- `type` is always the first key and decides how a note is read.
- Dates are ISO `YYYY-MM-DD`, no exceptions.
- Internal references are quoted wikilinks: `"[[ppc]]"`. Quote them in YAML, so
  `topics: ["[[ppc]]"]` and not `topics: [ppc]`.
- Filenames are lowercase ASCII with dashes; no diacritics, no spaces.
- A property exists only if something reads it — you, a template, or the search
  tool. A field nobody reads is a field that will be wrong within a month.
- Body text is yours, in your own words. Someone else's text belongs in
  `attachments/`, linked from the note.

## `type: source` — one card per source, in `sources/`

| Field | Required | Values |
| --- | --- | --- |
| `type` | yes | `source` |
| `medium` | yes | `article`, `video`, `podcast`, `book`, `other` |
| `title` | yes | quoted, same as the H1 |
| `summary` | yes | one sentence; may stay empty only while `status: new` |
| `author` | yes | person or channel |
| `url` | yes | empty only for `book` / `other` |
| `published` | yes | date the source came out |
| `captured` | yes | date you saved it |
| `status` | yes | `new`, `read`, `used` |
| `topics` | yes | at least one `"[[slug]]"`, each with a router |
| `aliases` | no | alternate titles, for search |
| `outputs` | no | `"[[...]]"` — notes produced from this source |
| `transcript` | no | path into `attachments/` |

Filename: `<author>--<slug>--<YYYY-MM-DD>.md`.

`status` is the pipeline, not a mood:

- `new` — landed, not processed. The 7-day clock is running.
- `read` — you wrote the digest. `summary` is filled.
- `used` — something concrete came out of it, and `outputs` names it. Never
  `used` without an output: that is how "I read it" quietly becomes a lie.

## `type: idea` — one thought, in `ideas/`

| Field | Required | Values |
| --- | --- | --- |
| `type` | yes | `idea` |
| `title` | yes | the claim, not the topic |
| `stage` | yes | `seed`, `shaped`, `drafted`, `published` |
| `captured` | yes | date the thought appeared |
| `topics` | yes | at least one `"[[slug]]"` |
| `sources` | no | `"[[source-card-basename]]"` this came from |
| `outputs` | no | `"[[...]]"` — where it went |
| `confidence` | no | `low`, `medium`, `high` |

Filename: `<slug>.md` — no date, the slug is the identity.

An idea is a claim you would defend in an argument, 3–8 sentences, plus the
counter-argument. A summary of someone else's text is a source card, not an idea.

## `type: topic` — a router in `topics/`

| Field | Required | Values |
| --- | --- | --- |
| `type` | yes | `topic` |
| `title` | yes | display name |
| `topics` | yes | exactly this file's own slug, e.g. `["[[ppc]]"]` |
| `aliases` | no | other names the topic goes by |
| `captured` | no | date the router was created |

A router navigates; it never accumulates content. If a router starts holding
digests, those digests belong in `sources/` and the router should link to them
through the `topics` property and backlinks.

Every value used in any `topics` list must have a router file. A card pointing at
`[[ppc]]` with no `topics/ppc.md` is a dead link from the search tool's point of
view: it still finds the card, but you lose the place that says what the topic
means and where it must not go.

A router with no cards is allowed — it is a declared intention. It expires: if
nothing has landed in it after 90 days, delete it rather than keep a promise you
are not keeping.

## Boundary between library and client work

The vault holds public sources and general knowledge. Campaign results, budgets,
client names, internal strategy and anything under NDA stay in the project that
owns them. When a source is only an excuse to talk about a client, the note goes
to the project, not here.

Each router restates this boundary in its `Boundaries` section, in the terms of
its own topic.

## Language

Keys, filenames and structure are English: they are read by tools and travel
between setups. Body text is in whatever language you think in — one language per
vault, not one per note.

## What the checker enforces

Errors that fail `bin/vault-check`:

- missing `type`, or a `type` that contradicts the folder (`sources/` holding an
  `idea`, for example)
- a required field that is missing or empty
- a value outside the allowed set (`status`, `stage`, `medium`, `confidence`)
- a date that is not `YYYY-MM-DD`
- a topic value that is not a quoted wikilink, or that has no router
- `status: used` with an empty `outputs`
- two source cards with the same `url`
- a filename that breaks the naming rule

Warnings it reports but does not fail on: unknown properties, empty routers, an
idea's `sources` link that resolves to nothing, cards older than 30 days with no
output, notes in `inbox/` older than 7 days.

---
type: topic
title: "{{title}}"
captured: "{{date:YYYY-MM-DD}}"
topics: ["[[{{title}}]]"]
aliases: []
---

# {{title}}

Why this topic interests me and where I use it. Two or three sentences: a router
that does not say what it is for becomes a folder.

> `topics` in the frontmatter must carry this file's own slug, `[[{{title}}]]` —
> rename one, rename the other. The checker fails on a router that does not point
> at itself.

## How to find

- Source cards: their `topics` property links here, so they appear in this note's
  backlinks. Nothing is listed by hand.
- Related topics: 
- `views/vault.base` filters cards by `topics`, judges currency by `published`
  and new arrivals by `captured`.

## Open questions

- 

## Boundaries

Public sources and general knowledge belong here. Campaign results, budgets and
internal strategy belong to the project that owns them, not to the shared library.

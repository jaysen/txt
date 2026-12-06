---
type: idea
date: 2026-12-06T17:00+02:00
status: sketch
related:
  - wiki-trails handoff
  - conversation-trails handoff
  - docs/design.md
tags:
  - idea
  - dev/planned
  - wiki
  - pkm
  - publictxt
---
see also [Obsidian WikiTrails Plugin](Obsidian%20Plugins/Obsidian%20WikiTrails%20Plugin.md)
# Wiki trails: the idea

**Pages hold conclusions. Trails hold the reasoning between them.**

A wiki trail is a recorded path through a set of pages. Each step points to a page. Between the steps, a short piece of prose called a *transition* says why one page led to the next. A trail is an object in its own right: you can name it, share it, fork it and cite it.

## The problem

- Wikis, note vaults and the web keep the *nodes* (pages) and the *edges* (links), but they lose the **paths**.
- Most understanding comes from a particular route through material: this, then that, because of this.
- That route lives in someone's head, a browser history or a chat log, and it disappears.
- Links say *that* two things connect. They don't say *why this connection mattered on this journey*.

## The idea

- **A trail is an ordered list of steps**, and each step is a reference to a page.
- **Transitions are the value.** Without them a trail is a playlist. With them it is an argument.
- **Point, don't copy.** Trails reference pages and never rewrite them. A summary is an optional layer on top.
- **Many trails can cross the same page.** Different people take different routes through the same material, and a page becomes a junction.
- **Trails are first-class.** They can be published, versioned, forked and cited, just like pages.

## Why it matters

- **Inspectable reasoning.** You can see how someone got to a conclusion, not just the conclusion itself. This is a design principle against opacity.
- **Teaching and onboarding.** "Read these 7 pages in this order, and here's why" is how expertise actually gets passed on.
- **The commons.** In a shared knowledge commons, trails turn a pile of pages into curated paths. Curating them is a contribution in its own right.
- **Memory.** Your own past trails show how you came to think what you think.

## Prior art

- **Vannevar Bush, "As We May Think" (1945).** The Memex had associative trails that a user could record, name and share. This idea descends directly from it.
- **Ted Nelson.** Hypertext and transclusion: content included by reference rather than copied.
- **Ward Cunningham's Federated Wiki.** Pages carry their fork and edit history across sites.
- **Andy Matuschak.** Evergreen notes, and "working with the garage door up": publishing the process, not just the output.
- **Adjacent tools:** reading lists, course syllabi, guided tours in documentation, browser history graphs. Each one captures part of the idea.

## Properties a good implementation needs

- **Plain, durable format.** A trail should be readable without the tool that made it.
- **Stable addresses.** A trail is only as good as its links. Pages move, change and disappear.
- **Pinned or live links.** A step can point to the version that was read (like a quote) or to the current version (to see where the page is now).
- **Cheap to make.** If recording a trail takes effort, nobody will do it. Ideally the path you actually took gets captured, and you prune it afterwards.
- **Discoverable.** On any page you can see which trails pass through it and where they go next.

## Open questions

1. **Granularity:** does a step point to a whole page, or to a passage within one?
2. **Rot:** what happens to a trail when the pages it points to change or disappear? Should it cache an excerpt?
3. **Forking and merging:** if two people extend the same trail, is that a merge or two trails linked to each other?
4. **Privacy:** a trail reveals the reader more than the pages do. What should the defaults be?
5. **The hard test:** what does a trail give you that a note full of links doesn't? And why did Memex-style trails never really get built?

## Related

- **Conversation trails:** an LLM conversation kept as an open, inspectable record. A conversation is a raw source for a trail, and distilling it produces one.
- **First implementation:** an Obsidian plugin in which a trail is a plain Markdown note. See `docs/design.md`.
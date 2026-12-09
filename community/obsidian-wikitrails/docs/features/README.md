---
mirror_remote: obsidian-wikitrails
mirror_repo: https://github.com/jaysen/obsidian-wikitrails
mirror_path: docs/features/README.md
mirror_branch: main
mirror_commit: 832593ce870ce0f05b31d0152ab0f0649e3f793d
mirror_blob: a8a00907f8a548509316334812cdc2ad1bada0ec
mirror_date: 2026-12-09T18:47:14+02:00
---
# Wiki trails: features

Dec 8, 2026 · What's built, and how it behaves. Decisions are in [design.md](../design.md), the sidebar's design in [sidebar-design-2.md](../sidebar-design-2.md), and what's next in [plan.md](../plan.md). Update a note when its feature changes.

| Feature | What it does | Code |
|---|---|---|
| [Trail model](trail-model.md) | Reads a trail note into nodes, context-notes and headings, in body order | `src/trail/` |
| [Walking a trail](walking.md) | Steps through nodes and context-notes, tracks where you are, and when you're off it | `src/trail/walk.ts`, `src/ui/trail-sidebar.ts` |
| [Timeline sidebar](timeline-sidebar.md) | The sidebar: toolbar, walk buttons, timeline, sections, other trails through the note | `src/ui/` |
| [Development](development.md) | Tests, fixtures and the test vault | `src/trail/testing/`, `wikitrails-test-vault/` |

## Commands

| Command | ID | Notes |
|---|---|---|
| **Open trail sidebar** | `open-trail-sidebar` | Also on the ribbon (route icon) |
| **Go to next step** | `next-step` | Next node or context-note. Available while the sidebar is open; bind a hotkey |
| **Go to previous step** | `previous-step` | Same |

## Not built yet

From the v0 scope in [design.md](../design.md): the **Add node** and **New trail** commands.

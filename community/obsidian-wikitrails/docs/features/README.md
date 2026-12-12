---
mirror_remote: obsidian-wikitrails
mirror_repo: https://github.com/jaysen/obsidian-wikitrails
mirror_path: docs/features/README.md
mirror_branch: main
mirror_commit: a7d2e173b1fbadbb1939dfe30b5e770b268f9372
mirror_blob: f3c683c7433dbf9458185fae156732720208294d
mirror_date: 2026-12-12T14:01:39+02:00
---
# Wiki trails: features

Dec 8, 2026 · What's built, and how it behaves. Decisions are in [design.md](../design.md), the sidebar's design in [sidebar-design-2.md](../sidebar-design-2.md), and what's next in [plan.md](../plan.md). Update a note when its feature changes.

| Feature | What it does | Code |
|---|---|---|
| [Trail model](trail-model.md) | Reads a trail note into nodes, context-notes and headings, in body order | `src/trail/` |
| [Walking a trail](walking.md) | Steps through nodes and context-notes, tracks where you are, and when you're off it | `src/trail/walk.ts`, `src/ui/trail-sidebar.ts`, `src/ui/trail-index.ts` |
| [Timeline sidebar](timeline-sidebar.md) | The sidebar: toolbar, walk buttons, timeline, sections, other trails through the note | `src/ui/` |
| [Development](development.md) | Tests, fixtures and the test vault | `src/trail/testing/`, `wikitrails-test-vault/` |

## Commands

Registered in `src/commands/index.ts`; `main.ts` only registers the view and calls it.

| Command | ID | Notes |
|---|---|---|
| **Open trail sidebar** | `open-trail-sidebar` | Also on the ribbon (route icon) |
| **Open trail** | `open-trail` | Fuzzy search over every trail; the one chosen becomes the active trail |
| **Create new trail** | `new-trail` | A trail note with front matter and a fresh ID, made active and opened for editing |
| **Go to next step** | `next-step` | Next node or context-note. Available while the sidebar is open and there's a step to go to; bind a hotkey |
| **Go to previous step** | `previous-step` | Same |

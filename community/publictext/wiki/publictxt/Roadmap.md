---
tags:
  - publictxt
  - docs
  - roadmap
mirror_remote: publictext
mirror_repo: https://github.com/publictxt/publictext
mirror_path: wiki/publictxt/Roadmap.md
mirror_branch: main
mirror_commit: 037f9b7903f70ad60237470f6e99f1493c0a9843
mirror_blob: e8af9d2e395a8a39d3c37eafb7ae5ed351091dbc
mirror_date: 2026-11-30T23:33:27+02:00
---
# Roadmap

## Status

| Component | Status |
|---|---|
| [Obsidian PublicTxt Facets](../../../../wiki/Projects/PublicTxt/projects/obsidian-plugins/publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md) | v1.0 released |
| [Obsidian PublicTxt Remotes](../../../../wiki/Projects/PublicTxt/projects/obsidian-plugins/publictxt-remotes/Obsidian%20PublicTxt%20Remotes%20Plugin.md) | In progress — follow repos, mirror and fork pages (desktop) |
| [PublicTxt Pages](../../../../wiki/Projects/PublicTxt/projects/PublicTxt-Pages/PublicTxt%20Pages.md) | Working — this site, [publictxt.github.io/publictext](https://publictxt.github.io/publictext/) |
| Format specification | Draft; the [working layout](Repository-Structure.md) follows PublicTxt-Pages |
| [WikiTool](../../../../wiki/Projects/PublicTxt/projects/WikiTool.md) | In progress |
| [PublicTxt.net](../../../../wiki/Projects/PublicTxt/projects/PublicTxt.net.md) | In progress |
| [CuratedCommons](../../../../wiki/Projects/PublicTxt/projects/CuratedCommons.md) | Specification stage |

## v1

1. Keep notes and writing in a Git repository — done
2. Publish to the web for free — done ([Publishing](../../../../wiki/Projects/PublicTxt/projects/PublicTxt-Pages/Publishing.md))
3. Pull selected pages from other people's PublicTxt repositories into a local aggregate view to browse and search — in progress: Obsidian PublicTxt Remotes follows, mirrors and forks; Obsidian PublicTxt Facets browses

## Next

- **Obsidian PublicTxt Remotes**: first release. Then merging forks and proposing changes upstream ([Later](../../../../wiki/Projects/PublicTxt/projects/obsidian-plugins/publictxt-remotes/Obsidian%20PublicTxt%20Remotes%20Plugin.md#later)).
- **Obsidian PublicTxt Facets**: source, source rating and copy filters, so mirrored and forked pages can be told apart while browsing.
- **PublicTxt-Pages**: `[[wikilinks]]` at sync (on hold), folder pages by any name, tag feeds ([Planned](../../../../wiki/Projects/PublicTxt/projects/PublicTxt-Pages/PublicTxt%20Pages.md#planned)).

## Later

- **Desktop and web apps** that hide Git, with a local cache for fast search
- **Community**: discussion, profiles, groups, moderation; public / semi-public / private content
- **MetaWeb**: a browser extension showing Git-stored notes about web pages; W3C Web Annotation export
- **Federation**: ActivityPub; Git commits as public records
- **Richer data**: RDF semantic edges, [weighted links and attributes](docs/ideas/weighted-links-and-attributes.md), a TerminusDB graph backend, reputation and peer review

Deferred until the v1 aggregation-and-publish story works and is used. Triggers for each are in [IDEAS.md](docs/IDEAS.md).

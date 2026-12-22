---
bookmark: https://github.com/publictxt/publictext
tags:
  - publictxt
  - project
  - docs
fork_remote: publictext
fork_repo: https://github.com/publictxt/publictext
fork_source: obsidian://open?vault=publictext&file=wiki%2Fpublictxt%2FPublicTxt.md
fork_path: wiki/publictxt/PublicTxt.md
fork_branch: main
fork_commit: 92c7bf9282d02678e484b80b0702c9722b47db70
fork_blob: 44980ea258c7c226333b75d00c5cb1486d03b8dc
fork_date: 2026-12-22T17:07:07+02:00
---
# Overview

is an experiment in using Git repositories as an interoperability layer and online storage for public and community knowledge. By using free Git hosting and plain-text Markdown, individuals and communities can share, curate and collaborate on content without a centralised platform or paid infrastructure.

Desktop and web tools sync between local working copies and one or more Git repositories, **selectively aggregate content from other people's repositories**, and publish to the web with static site generation - all on plain Markdown that outlives the tooling.

## Core ideas

- **Plain text first** - Markdown with standard `[text](page.md)` links, readable by any static-site host with no conversion. Tags are front matter `tags:` or inline `#hashtags`.
- **Zero-cost storage and hosting** - free Git hosting for storage, distribution and static sites.
- **Static website generation** - [PublicTxt Pages](projects/PublicTxt-Pages/PublicTxt%20Pages.md): push and you're live, with full-text search and facets. See [Publishing](projects/PublicTxt-Pages/Publishing.md).
- **Selective aggregation** - pull chosen content from other repositories into a local aggregate. 
- **Obsidian compatible** - the repository works well as an Obsidian vault.
	- [Obsidian PublicTxt Facets](projects/obsidian-plugins/publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md) bring faceted browsing (like the website) into the Obsidian editor.
	- [Obsidian Markdown Remotes](projects/obsidian-plugins/publictxt-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md) follows repos and forks their pages.


## Use cases

- Personal knowledge management, with version control and free hosting
- Distributed blogging others can subscribe to and aggregate
- Research and learning: pull peers' content into a local view
- Lightweight community wikis, using Git's own collaboration (pull requests, branches, forks)


## from the README 
![README](../../../README.md)
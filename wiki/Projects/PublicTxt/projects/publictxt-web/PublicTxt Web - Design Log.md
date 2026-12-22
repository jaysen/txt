---
fork_remote: publictext
fork_repo: https://github.com/publictxt/publictext
fork_source: obsidian://open?vault=publictext&file=wiki%2Fpublictxt%2Fprojects%2Fpublictxt-web%2FPublicTxt%20Web%20-%20Design%20Log.md
fork_path: wiki/publictxt/projects/publictxt-web/PublicTxt Web - Design Log.md
fork_branch: main
fork_commit: 92c7bf9282d02678e484b80b0702c9722b47db70
fork_blob: bf6e1c3761500ed2afefe592dd835c2e7b2421c3
fork_date: 2026-12-22T17:07:07+02:00
---
Dated exploration for [PublicTxt Web](PublicTxt%20Web.md). Entries are append-only.

- When an idea settles, promote it: decisions go to an ADR, contracts to `spec/`, and current design to the component page.
- Then mark the entry `promoted → <link>`.

## Entry format

```
## YYYY-MM-DD — <topic>
Context:   why this came up
Options:   what was considered
Leaning:   current preference + reason
Open:      what would change the leaning
Promoted:  → ADR / spec / page (when settled)
```

## Entries

| Date | Topic | Status |
| --- | --- | --- |
| 2026-11 | [Aggregator in Elixir: process-per-repo, single-writer index, committed snapshots](PublicTxt%20Aggregator%20-%20Elixir%20Design%20Log.md) | Open: promote the design to [PublicTxt Aggregator](PublicTxt%20Aggregator.md); decisions to ADRs after the spike |
| 2026-11 | Committed indexes vs ADR-0003 | Open: needs an ADR |
| 2026-11 | Node federation: following index repos and trust lists, hop limit | Open: needs `spec/consent-and-trust.md` |

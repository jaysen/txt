---
mirror_remote: obsidian-wikitrails
mirror_repo: https://github.com/jaysen/obsidian-wikitrails
mirror_path: docs/features/development.md
mirror_branch: main
mirror_commit: 832593ce870ce0f05b31d0152ab0f0649e3f793d
mirror_blob: 0b6a52432350abe7832d29fd6b4d1caeea0957e3
mirror_date: 2026-12-09T18:47:14+02:00
---
# Development

## Commands

```bash
npm run dev     # rebuild main.js on change
npm run build   # type-check and production build
npm run lint
npm test        # Vitest
```

## Test vault

`wikitrails-test-vault/` is an Obsidian vault for trying the plugin. Its plugin folder, `.obsidian/plugins/wikitrails/`, holds symlinks to the repo's `main.js`, `manifest.json` and `styles.css`, so each build shows up there; reload the plugin (or use the Hot Reload community plugin) to load it. `.obsidian/` is ignored by git, so recreate the symlinks after a fresh clone:

```bash
cd wikitrails-test-vault/.obsidian/plugins/wikitrails
for f in main.js manifest.json styles.css; do ln -sfn "../../../../$f" "$f"; done
```

Edit the vault freely: the tests don't read it.

## Tests

The tests in `src/trail/` run without Obsidian:

- **`testing/fake-cache.ts`** builds a `CachedMetadata` from the small subset of Markdown the fixtures use. It follows Obsidian's shapes, including the `parent` quirk described in [trail-model.md](trail-model.md), but it is not Obsidian's parser. A difference from the real cache shows up in the vault, not in the tests.
- **`testing/fixtures/`** holds frozen copies of the three test-vault trails as first written. `testing/test-vault.ts` loads them and resolves links against a fixed list of the vault's notes.

To test a new case, add a fixture, rather than editing the vault trails the existing tests rely on.

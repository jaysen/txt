---
mirror_remote: obsidian-wikitrails
mirror_repo: https://github.com/jaysen/obsidian-wikitrails
mirror_path: docs/features/development.md
mirror_branch: main
mirror_commit: a7d2e173b1fbadbb1939dfe30b5e770b268f9372
mirror_blob: 379b457e097decbd28cc348f20168cd8f37fcd3a
mirror_date: 2026-12-12T14:01:39+02:00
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

Each test sits next to the code it tests, as `name.test.ts` beside `name.ts`. Helpers the tests share (fakes, loaders, fixtures) go in a `testing/` folder; it holds no tests. Tests run without Obsidian, so they cover pure code: `src/trail/` and `src/settings.ts`.

The trail tests use:

- **`testing/fake-cache.ts`** builds a `CachedMetadata` from the small subset of Markdown the fixtures use. It follows Obsidian's shapes, including the `parent` quirk described in [trail-model.md](trail-model.md), but it is not Obsidian's parser. A difference from the real cache shows up in the vault, not in the tests.
- **`testing/fixtures/`** holds frozen copies of the three test-vault trails as first written. `testing/test-vault.ts` loads them and resolves links against a fixed list of the vault's notes.

To test a new case, add a fixture, rather than editing the vault trails the existing tests rely on.

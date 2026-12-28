# AGENTS.md

The plugin catalog for `novotnyllc` plugins, published to both Codex and
Claude Code. It carries no plugin source — only pins to other repositories.

## Always

- Three files describe the catalog and must never diverge:
  - `.claude-plugin/marketplace.json` — Claude Code schema, carries `version`
  - `.agents/plugins/marketplace.json` — Codex schema, sha only
  - `.agents/plugins/plugin-versions.json` — version companion to the Codex
    manifest, plus each entry's `path` and `repository`
- Never hand-edit those files to repin. Run:

  ```sh
  scripts/repin NAME SHA VERSION
  ```

  It updates the sha in both marketplace manifests, the `version` in
  `.claude-plugin/marketplace.json` and `plugin-versions.json`, and
  `plugin-versions.json`'s `generatedAt` — then verifies. Each entry's
  `path` is preserved untouched.
- Pins are full 40-character shas. `repin` rejects anything shorter before
  writing a byte.
- A plugin whose source has no `sha` (unpinned, or `ref`-tracked) is not
  repinnable — `repin` fails loudly rather than inventing a field.

## Verify

```sh
scripts/repin check
```

Fails on any sha disagreement between the two marketplace manifests, any
version disagreement between `.claude-plugin/marketplace.json` and
`plugin-versions.json`, and any catalog entry missing from
`plugin-versions.json`. `repin` runs it automatically after every write.

A repin is all-or-nothing: every file is staged and validated in memory before
any is written, so a name missing from — or unpinned in — one of the three files
aborts with nothing touched, never a half-updated catalog. `scripts/repin
selftest` proves it (a refused partial catalog leaves no partial write, and a
consistent one writes all three), on a throwaway temp catalog, never the pins.

`scripts/repin` is python3 stdlib only — no dependencies, no install step.
GitHub Actions (`.github/workflows/catalog-consistency.yml`) runs `scripts/repin check` on pull requests and pushes to `main`. Run both `repin check` and `repin selftest` locally.

## Merging

PRs land through the Mergify merge queue (`.mergify.yml`), squashed into one commit on `main` titled and described by the PR; merge commits and rebase merges are turned off. Do not merge by hand. Mergify queues a PR once it is not a draft, its required checks are green, every review thread is resolved, and it is authored by clairernovotny or approved by someone with write access. Add the `do-not-merge` label to hold one back.

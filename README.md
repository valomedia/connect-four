# Connect Four

A small Vite, React, and TypeScript implementation of the classic Connect Four game.
Players take turns dropping red and blue tokens into a seven-column board until one player connects four tokens in a row, column, or diagonal.
The repository also serves as a sandbox for training and coding challenges.

## Getting started

Install dependencies from the lockfile:

```sh
npm ci --include=dev
```

Start the local development server:

```sh
npm run dev
```

Then open the Vite URL printed in the terminal.

## Releases

[CD](.github/workflows/cd.yml) is scheduled for Tuesdays at 00:00 UTC
and can also be dispatched manually on `main` after CI succeeds for that commit.
It uses the shared [semantic-release workflow](https://github.com/valomedia/github-workflows/blob/v3.0.1/README.md#sematic-releaseyml)
to build and publish GitHub releases with `v<version>` tags.
`fix:` and `perf:` produce patches,
`feat:` produces a minor release,
and breaking changes produce a major release.
Commits that do not match a release rule produce no release.
The workflow does not publish to npm or change the version in `package.json`.
Releases include GitHub's source archives without uploading build assets.

The [historical release mapping](docs/release-migration.md) records the versions
and unchanged commits leading up to the `v1.0.0` baseline.

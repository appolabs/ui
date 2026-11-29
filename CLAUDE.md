# CLAUDE.md

Instructions for contributors and coding agents working in this repository.

## Pre-commit Health Check

Run these before committing. CI runs the same pipeline and fails if any of them fails:

```bash
pnpm lint        # eslint: catches unused imports and type errors exposed as lint rules
pnpm typecheck   # tsc --noEmit: full type check
pnpm test        # vitest run
pnpm build       # tsup: confirms the dist output is valid
```

Run all at once:

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

## Formatting

Do not run prettier or `pnpm format` over existing files: the `.prettierrc` differs from the style of the committed code and would rewrite unrelated lines. Match the surrounding style and rely on eslint.

## Known CI Issues

- **Node 22.22.2 + npm**: Node 22.22.2 ships with a broken npm 10.9.7 (missing `promise-retry` internal dependency). The release workflow is pinned to Node 20 to avoid this. Do not bump `node-version` in `.github/workflows/release.yml` to 22 until this is resolved upstream (tracked in nodejs/node#62425).

## Release

Releases are automated on every push to `master`. The workflow in `.github/workflows/release.yml`:

1. Checks whether the current `package.json` version is already tagged; if so, bumps the patch version.
2. Runs lint, typecheck, test and build.
3. Publishes to npm with provenance through OIDC Trusted Publishing.
4. Creates a GitHub release.

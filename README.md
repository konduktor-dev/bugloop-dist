# @konduktor/bugloop-* — tarball distribution

Public distribution channel for Konduktor's Bugloop packages.

**Source of truth:** private monorepo at [`konduktor-dev/konduktor`](https://github.com/konduktor-dev/konduktor)
→ packages at `packages/bugloop-core`, `packages/bugloop-next`,
`packages/bugloop-admin-ui`, `packages/bugloop-agent-github`,
`packages/bugloop-adapter-supabase`.

**Why this repo exists:** npm first-publish for new scoped
`@konduktor/bugloop-*` names is blocked by
[npm/cli#8869](https://github.com/npm/cli/issues/8869) (pitfall 22a).
Until that's fixed, tarballs ship as GitHub Release assets here. When
npm unblocks, packages flip to npm under their canonical names.

## Consumer install

```json
{
  "dependencies": {
    "@konduktor/bugloop-core": "https://github.com/konduktor-dev/bugloop-dist/releases/download/bugloop-v0.9.0/konduktor-bugloop-core-0.9.0.tgz",
    "@konduktor/bugloop-next": "https://github.com/konduktor-dev/bugloop-dist/releases/download/bugloop-v0.9.0/konduktor-bugloop-next-0.9.0.tgz",
    "@konduktor/bugloop-admin-ui": "https://github.com/konduktor-dev/bugloop-dist/releases/download/bugloop-v0.9.0/konduktor-bugloop-admin-ui-0.9.0.tgz",
    "@konduktor/bugloop-agent-github": "https://github.com/konduktor-dev/bugloop-dist/releases/download/bugloop-v0.9.0/konduktor-bugloop-agent-github-0.9.0.tgz",
    "@konduktor/bugloop-adapter-supabase": "https://github.com/konduktor-dev/bugloop-dist/releases/download/bugloop-v0.9.0/konduktor-bugloop-adapter-supabase-0.10.0.tgz"
  }
}
```

## Release cadence

Every bump of any `packages/bugloop-*/package.json` in the source
monorepo auto-creates a new `bugloop-v<version>` release here via the
source repo's `release.yml` workflow. Version tagged against
`packages/bugloop-core`'s version (all 5 bump in lockstep via
Changesets' `updateInternalDependencies=patch`).

## Read-only

This repo holds no source. Pull requests will be closed. File issues
against the source monorepo.

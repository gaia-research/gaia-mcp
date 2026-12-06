# Deprecation

`gaia-mcp` (published as `@gaia-research/mcp` and its npx-friendly alias
`skill-hell`, both currently at `0.4.0`) is **deprecated in favor of the
Skill Heaven Claude Code plugin**.

## What happened

The MCP server this repo publishes has been ported in-repo to the Skill
Heaven monorepo, [`gaia-research/gaia-skill-heaven`](https://github.com/gaia-research/gaia-skill-heaven),
as `packages/skill-summon`, and esbuild-bundled directly into the Claude Code
plugin at `plugins/skill-heaven/mcp/skill-summon.mjs`. The plugin ships its
own server: no npx, no sibling checkout, no external binary, no runtime
dependencies. That supersedes what this repo publishes.

## What does *not* change

- **Nothing is unpublished.** `@gaia-research/mcp` and `skill-hell` remain
  installable on npm at their current versions. Existing `install.sh` copies,
  pinned installs, and anything already depending on these packages keeps
  working exactly as before.
- **This repository is not archived or deleted.** The code, issues, and
  history stay available for reference.
- Deprecated means *don't start new work here* — not *it broke*.

## Done: `npm deprecate`

Both npm packages are marked deprecated in the registry, so `npm install` and
`npm view` print a pointer to the plugin. As of 2026-12-06,
`npm view @gaia-research/mcp deprecated` and `npm view skill-hell deprecated`
both return:

> Superseded by the Skill Heaven Claude Code plugin, which bundles this server
> — nothing to install separately. Still installable and not unpublished, but
> no longer developed: https://github.com/gaia-research/gaia-skill-heaven

This only sets the registry's deprecation notice. Nothing is unpublished, and
no package contents were modified. It is reversible by a holder of the npm
publish credentials with `npm deprecate <pkg> ""`.

Nothing else is required for the deprecation itself; this document, together
with the banners on the root and alias `README.md`, is the rest of the
closeout.

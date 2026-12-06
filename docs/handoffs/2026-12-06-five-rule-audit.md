# Handoff: five-rule audit remediation (2026-12-06)

Audit issue: https://github.com/gaia-research/gaia-mcp/issues/22 (umbrella: gaia-research/gaia-skill-tree#2668). Deprecated repo: no product work, docs and release-gate script fixes only.

## Findings addressed

- **F1 (rule 4)**: `DEPRECATION.md` and `README.md` said `npm deprecate` was outstanding. Verified done: `npm view @gaia-research/mcp deprecated` and `npm view skill-hell deprecated` both return the "Superseded by the Skill Heaven Claude Code plugin..." notice. `DEPRECATION.md` "Outstanding" section replaced with a "Done" section (current registry message, nothing unpublished, reversible via `npm deprecate <pkg> ""`); README "pending" wording replaced.
- **F2 (rule 5)**: `scripts/test-package.mjs` set `GAIA_REGISTRY_URL` / `GAIA_NAMED_SKILLS_URL`, which `src/bin/gaia-mcp.ts` no longer reads (renamed to `TREE_URL` / `TREE_NAMED_URL`). Script now sets the current names, and additionally fails if the packed server never requested `/generic.json` from the fixture server.

## Validation evidence

- Before fix, `npm run test:package` (no network to gaiaskilltree.com): failed with "Packed server did not return the expected search result."
- After fix, `npm run test:package`: "Clean package install and stdio query passed."
- Old env names with the new assertion present (temp copy, since removed): fails with the same error, so the fixture is demonstrably what the check depends on.
- `grep -rn "GAIA_REGISTRY_URL\|GAIA_NAMED_SKILLS_URL"` (excluding node_modules, dist) returns nothing.
- `npx prettier --check scripts/test-package.mjs` passes. `npm run check` result: see PR body.

## Real usage

Ran the packed tarball install and stdio MCP query end to end via `npm run test:package` in a sandbox without access to the live site.

## Not addressed

None. No product, package, or version changes; nothing published.

## Limitations

- `README.md` and `DEPRECATION.md` are not covered by the repo's prettier gate (and already failed `prettier --check` before this change); not reformatted to avoid churn.
- The deprecation message is quoted as of 2026-12-06 and may change in the registry.

## Owner decisions

None required.

Independent review: pending (separate reviewer, recorded by campaign lead).

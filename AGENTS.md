# AGENTS.md; sales-tax

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: US sales tax document arithmetic: nexus-gated, destination-sourced, exact rational rates, explicit rounding scope. Rates and taxability are inputs; the rate database is a data service, not a library -- the crate does document arithmetic, the service owns the rates. The US counterpart of the vat-rules/vat-return chain. Registered 2026-10-27; graduates to core when a consumer composes it.

| Registry | |
|---|---|
| area | money |
| status | support |
| crates.io | `sales-tax` |
| site | https://sales-tax.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest and policy scope | `Cargo.toml` |
| Advisory audit and license policy | `deny.toml` |
| Supply-chain policy | `supply-chain/` |
| Property test suite and regressions | `tests/` |
| CI gates for this repo | `.github/workflows/` |
| Registry entry (tier, area, status) | `../engineering-standards/estate.yml` |

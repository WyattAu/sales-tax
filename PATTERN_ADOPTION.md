# PATTERN_ADOPTION

Pattern relationships for sales-tax, declared against the WyattAu
pattern canon per references/adoption-format.md. Rows claim what the
code shows; patterns with no relationship here are omitted.

| Pattern | Status | Evidence |
|---|---|---|
| P11 | partial | src/lib.rs:155 (PerDocument versus PerLine rounding scope over i64 minor units at src/lib.rs:147, with exact rational rates at src/lib.rs:99; no partition operator, the tax stack is summed not split) |
| P64 | adopted | tests/properties.rs:53 (taxes are never negative; the two rounding scopes stay within half a unit per line per jurisdiction, tests/properties.rs:72) |
| X4 | partial | README.md:9 (nexus doctrine pinned to South Dakota v. Wayfair, 2018; the rate registry stays an input at src/lib.rs:119 instead of being encoded) |

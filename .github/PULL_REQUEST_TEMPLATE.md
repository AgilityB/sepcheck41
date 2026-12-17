## Summary

- Describe what this pull request changes and why.
- Reference the related issue (for example, `Closes #<issue>`).

## SEP-41 & Harness Scope

- [ ] Mapped changed checks to specific SEP-41 clauses or explicitly labeled them as harness-specific.
- [ ] For changed assertions, included both a passing control and a failing regression for the intended reason.
- [ ] Preserved the distinction between setup errors, measured invariant violations, and incomplete results (and used targeted auth in authorization tests).

## Verification

- [ ] `cargo fmt --check`
- [ ] `cargo clippy --locked --all-targets -- -D warnings`
- [ ] `bash scripts/run-host-conformance.sh`
- [ ] `bash scripts/verify-all.sh ./target/evidence` (when modifying fixtures, CLI, reports, or assertions; pair with `python3 scripts/check-flagship-reports.py target/evidence target/evidence/reference_token_wasm.wasm`)

### Toolchain & Environment Notes

- Rust / Cargo: `1.95.0` (`rustfmt`, `clippy`, `wasm32v1-none`), Stellar CLI `28.1.0`, Python `3.9+` (`docs/REPRODUCIBILITY.md`).
- Note any non-default environment or command results here.

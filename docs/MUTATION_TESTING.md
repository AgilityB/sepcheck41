# Mutation Testing & Negative Controls

`sepcheck41` verifies behavioral, authorization, and SAC parity checks against reference controls (`ReferenceSep41Token`, `MapEventsReferenceToken`, and `StellarAssetContract` v2) and isolated single-defect mutants in `src/fixture_tokens.rs` (`DefectiveSep41Token`, `MissingEventsToken`, `WrongEventPayloadToken`, `NegativeAmountToken`, `WrongBalanceMutationToken`, `WrongAllowanceMutationToken`, `AcceptsPastApproveToken`, and `MissingAuthToken`), using `exact_mutant_failures` in `src/main.rs`.

## Verification

```bash
cargo test --locked --test falsifiable_tokens_test
cargo run --locked -- verify --format json
bash scripts/verify-all.sh ./target/evidence
python3 scripts/check-flagship-reports.py target/evidence target/evidence/reference_token_wasm.wasm
```

# Troubleshooting Verdicts and Harness Setup

This guide maps the structured verdicts returned by the host, parity, and WASM runners to their likely causes and concrete fixes. Use it with the [CLI Guide](CLI_GUIDE.md).

## Quick Reference

### Overall host verdict

| Value | Meaning | Next action |
|---|---|---|
| `BEHAVIOR_PASS` | Every host check passed and report integrity is consistent. | No action required. |
| `BEHAVIOR_FAIL` | A completed check contradicts a requirement. | Inspect the failed requirement rows and fix the contract behavior or event/state handling. |
| `PARTIAL_VERIFICATION` | Some checks are unsupported; no fail or execution error was recorded. | Investigate unsupported checks and determine whether the contract or host setup must provide the missing capability. |
| `INCONCLUSIVE` | There are no checks or a check could not establish a result. | Provision a complete test case and check constructor/read setup. |
| `EXECUTION_ERROR` | The integrity of the checks is inconsistent, or a harness/execution error occurred. | Correct `passed`/`CheckStatus` consistency or repair the setup shown in `HARNESS-EXECUTION`. |

### Host check status

| Value | Meaning | Next action |
|---|---|---|
| `PASS` | The check established the expected behavior. | No action required. |
| `FAIL` | The completed behavior contradicted the requirement. | Fix the contract mutation, authorization, or event behavior reported by the check. |
| `UNSUPPORTED` | The contract or environment did not expose the capability needed by the check. | Verify the contract interface and protocol/host version. |
| `INCONCLUSIVE` | A required observation could not establish a result. | Remove initialization or read-state gaps and rerun. |
| `EXECUTION_ERROR` | The host/harness could not complete the check. | Inspect the detail and resolve the setup or execution exception. |

### External WASM verdict

| Value | Meaning | Next action |
|---|---|---|
| `INTERFACE_VALID` | The WASM, `contractspecv0`, exports, host registration, and five read probes all passed. | Stateful conformance still requires the behavioral/parity suites. |
| `INTERFACE_INVALID` | The magic header, contract spec, required exports, or SEP-41 signatures/ABI are invalid. | Build the contract with valid SEP-41 metadata and all ten required exports. |
| `PARTIAL_VERIFICATION` | Interface metadata and registration passed, but one or more live read probes failed. | Initialize or provision the contract and verify that balance/allowance/name/decimals/symbol reads are observable. |
| `INCONCLUSIVE` | Valid exports exist, but registration requires constructor arguments and was skipped. | Initialize the contract in the caller or provide constructor parameters in the environment, as supported. |
| `EXECUTION_ERROR` | Soroban host registration or another unexpected execution step failed. | Inspect `host_registration_error` or `wasm_validation_error` and correct the WASM/build/runtime setup. |

### SAC parity status

| Value | Meaning | Next action |
|---|---|---|
| `MATCH` | SAC and custom outcomes matched according to the expectation. | No action required. |
| `EXPECTED_DIVERGENCE` | Outcomes differed in one of the explicitly documented SAC/custom expectation modes. | Confirm the documented divergence is intentional. |
| `UNEXPECTED_DIVERGENCE` | Outcomes did not match the selected parity expectation. | Fix the custom contract behavior or the incorrect expectation/scenario. |
| `INCOMPLETE` | A `Missing` outcome prevented classification. | Ensure both SAC and custom scenarios return an observable result. |
| `EXECUTION_ERROR` | An execution error occurred in SAC or custom execution. | Repair the harness/setup and inspect the execution detail. |

## `HARNESS-EXECUTION` Setup Errors

These setup failures are reported by `validate_setup` or `run_against_custom_contract`. Their detail text begins with `setup:`.

| Symptom/detail | Fix |
|---|---|
| `need protocol >= 29 and room to advance ...` for the behavioral suite | Use protocol 29 or newer and a ledger sequence in `1..=u32::MAX - 76`. |
| `need protocol >= 29 and room to advance ...` for SAC parity | Use protocol 29 or newer and a ledger sequence in `1..=u32::MAX - 21`. |
| `owner, recipient and spender must be distinct` | Supply three different `Address` values for owner, recipient, and spender. |
| `need owner >= 1000, recipient = 0 and allowance = 0; got (...)` | Provision the behavioral owner with at least 1,000 base units, the recipient with zero, and no owner-to-spender allowance. |
| `need owner balance >= 500; got <balance>` | Fund the SAC-parity owner with at least 500 base units. |
| `balance(owner) failed` or `balance(recipient) failed` | Make the token's balance read callable and initialized for both addresses. |
| `muxed recipient must carry an ID` | Construct the muxed recipient with a numeric ID. |
| `muxed base must be separate from the scenario actors` | Use a muxed base address that does not equal the owner, recipient, or spender. |

The WASM inspector can also report constructor or host registration issues:

- `constructor arguments required; host registration was skipped` means `__constructor` declares parameters. Initialize by supplying the required constructor inputs or skip host registration for the static interface check.
- `failed to decode contractspecv0 XDR` or missing/duplicate/invalid spec signatures means the embedded contract specification is not usable by the inspector.

## Common Integration Problems

### Forgot `env.mock_all_auths()` in the behavioral suite

The behavioral runner must set up authorization before running contract calls:

```rust
env.mock_all_auths();
```

Use this only for the behavioral suite. The separate authorization-enforcement suite intentionally uses no global mock and supplies targeted `MockAuth` entries.

### Reused the same `Env` between behavioral and auth suites

State and authorization setup can carry over between suites. Repeat provisioning in a fresh environment for the behavioral suite and another fresh environment for `run_auth_enforcement_suite`.

### Reused a WASM `Env` or state incorrectly

A constructor with parameters may return `INCONCLUSIVE` because registration is skipped. A WASM that needs initialization or stored state may return `PARTIAL_VERIFICATION` because live read probes fail. Supply constructor/state setup first, or limit the result to static interface verification.

### Ledger is at a boundary

The behavioral suite needs enough room to advance from the current ledger. The SAC parity suite needs a larger or smaller advance allowance according to its validation range. Avoid ledgers `0`, the high-end ledger range limits, and ledgers that prevent the suite's `+20`/`+51` progression.

### Report gives `EXECUTION_ERROR` instead of a behavioral result

Check the report detail for `HARNESS-EXECUTION` and `setup:` text first. Then verify protocol version, ledger bounds, distinct actors, balances, allowance, contract initialization, and authorization setup.

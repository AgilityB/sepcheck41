# SEP-41 Events Reference

`sepcheck41` decodes and validates live Soroban `xdr::ContractEvent` records emitted by target token contracts against **SEP-41 v0.5.2** (plus the **SEP-41 v0.4.1+** clawback event restriction) in `src/sep41_events.rs`.

## Core Types

### `Sep41EventKind` & `EventDataFormat`

- `Sep41EventKind`: `Approve`, `Transfer`, `Burn`, `Mint`, `Clawback` (`snake_case` serialized).
- `EventDataFormat`:
  - `SingleValueOrVec`: single `i128` scalar payload (for `transfer`, `burn`, `mint`, `clawback`) or a 2-element `Vec` `[amount: i128, live_until_ledger: u32]` (for `approve`).
  - `Map`: `ScVal::Map` with symbol keys (e.g., `amount`, `live_until_ledger`, `to_muxed_id`, and optional additional fields).

### `ParsedSep41Event`

Returned when a matching event passes topic, payload, and uniqueness validation:

- `kind`: `Sep41EventKind`
- `format`: `EventDataFormat`
- `amount`: `i128`
- `live_until_ledger`: `Option<u32>` (`Some(...)` for `approve`, `None` otherwise)
- `has_muxed_id`: `bool`
- `muxed_id_u64`: `Option<u64>` (populated when `to_muxed_id` is `ScVal::U64(id)`)

### `EventError` and `HostCheckOutcome::event_error`

`EventError` classifies event validation failures into three variants:

- `EventError::Invalid(String)`: missing expected event, mismatched topic addresses or amounts/expiry, invalid/unexpected `to_muxed_id`, non-symbol map keys, or prohibited concurrent `burn`/`transfer` during `clawback`.
- `EventError::Unsupported(String)`: event data payload has an unsupported `ScVal` shape (such as `ScVal::Void` instead of a valid scalar, vector, or map).
- `EventError::Inconclusive(String)`: multiple matching events with the same topic name and address prefix appear in the captured event slice (`require_unique_event`).

In `src/host_runner.rs`, `HostCheckOutcome::event_error` maps `EventError` directly onto `CheckStatus` with `passed: false`:

| `EventError` Variant | `CheckStatus` in `HostCheckOutcome` | Meaning in Runner |
| --- | --- | --- |
| `EventError::Invalid` | `CheckStatus::Fail` | Event missing or violates SEP-41 topic/payload/uniqueness/clawback rules |
| `EventError::Unsupported` | `CheckStatus::Unsupported` | Event data uses an unsupported `ScVal` structure |
| `EventError::Inconclusive` | `CheckStatus::Inconclusive` | Duplicate matching events make evidence ambiguous |

## Filtering & Validation Functions

### `contract_events_for(env, events, contract_id)`

Converts `contract_id` to a `ContractId` (`ScAddress::Contract`) and returns a cloned `Vec<ContractEvent>` containing only `ContractEventType::Contract` events whose `contract_id` matches the target contract (excluding other contracts and `ContractEventType::System` events).

### `validate_approve_event`

- **Topics**: `["approve", from: Address, spender: Address, ...]` (extra trailing topics are permitted).
- **Data**:
  - `Vec` of length 2: `[amount: i128, live_until_ledger: u32]`.
  - `Map` with symbol keys: `amount: i128` and `live_until_ledger: u32` (extra keys allowed).
- **Uniqueness**: enforces a single matching `approve` event for `(from, spender)`.

### `validate_transfer_event`

- **Topics**: `["transfer", from: Address, to: Address, ...]`.
- **Data**:
  - Single `i128`: valid when `expected_muxed_id` is `None` and amount matches.
  - `Map` with symbol keys: reads `amount: i128` and optional `to_muxed_id`.
- **Muxed ID handling**:
  - `to_muxed_id` absent or `ScVal::Void` sets `(has_muxed_id = false, muxed_id_u64 = None)`.
  - `ScVal::U64(id)`, `ScVal::String(_)`, or 32-byte `ScVal::Bytes` (`BytesN<32>`) mark `has_muxed_id = true` (with `muxed_id_u64 = Some(id)` only for `U64`). Any other `to_muxed_id` type returns `EventError::Invalid`.
  - When `expected_muxed_id` is `Some(req_id)`, requires a `Map` event with `to_muxed_id == Some(req_id)`. When `expected_muxed_id` is `None`, rejects non-void `to_muxed_id` entries.

### `validate_burn_event` & `validate_mint_event`

- **`burn` topics**: `["burn", from: Address, ...]`; **data**: `amount: i128` or `Map` with `amount: i128`.
- **`mint` topics**: `["mint", to: Address, ...]`; **data**: `amount: i128` or `Map` with `amount: i128` and optional `to_muxed_id` (parsed via the same `muxed_id` helper).

### `validate_clawback_event`

- **Concurrent-event check (SEP-41 v0.4.1+)**: scans contract events first and returns `EventError::Invalid` if any event has first topic `"burn"` or `"transfer"`.
- **Topics & data**: `["clawback", from: Address, ...]` with `amount: i128` or `Map` containing `amount: i128`.

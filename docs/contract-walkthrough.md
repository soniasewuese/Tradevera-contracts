# Tradevera contract walkthrough

[Back to the README](../README.md#getting-started)

These examples use the workspace root, a POSIX-compatible shell, `jq` and Stellar CLI 28. The Loan Manager release WASM and optimizer have been verified locally. The settlement trace follows the Rust interface. Its build must succeed before the CLI can load an ABI or submit these calls. No contract ID or network deployment is assumed.

## Build and inspect locally

```sh
rustup target add wasm32v1-none
cargo fetch --locked
OUT=target/wasm32v1-none/release
cargo build --release --target wasm32v1-none --locked -p loan_manager
stellar contract info interface --wasm "$OUT/loan_manager.wasm"
stellar contract optimize --wasm "$OUT/loan_manager.wasm"
```

The last command writes `loan_manager.optimized.wasm`. CLI 28 also supports the combined `stellar contract build --package loan_manager --locked --optimize` command. For local contract tests, Cargo runs the Soroban host and test fixtures in process. The settlement fixture registers and funds a test token, initializes the contract and constructs milestones without RPC or wallet setup. [Local fixture](../contracts/tradevera-contracts/src/test_common.rs)

## Testnet identities and assets

Use dedicated testnet identities. The generation commands below assume the aliases are new. If they already exist, use those identities and check their testnet balances. Funding supplies testnet XLM. This example uses its native Stellar Asset Contract for escrow.

```sh
export STELLAR_NETWORK=testnet
for who in admin buyer supplier logistics arbiter; do
  stellar keys generate "tv-$who" --network testnet --fund
done
ADMIN=$(stellar keys public-key tv-admin)
BUYER=$(stellar keys public-key tv-buyer)
SUPPLIER=$(stellar keys public-key tv-supplier)
LOGISTICS=$(stellar keys public-key tv-logistics)
ARBITER=$(stellar keys public-key tv-arbiter)
TOKEN=$(stellar contract id asset --asset native --network testnet)
```

### Deploy the Loan Manager independently

```sh
LOAN_ID=$(stellar contract deploy --network testnet --source tv-admin \
  --wasm "$OUT/loan_manager.optimized.wasm")
stellar contract invoke --id "$LOAN_ID" --network testnet --source tv-admin -- \
  init --admin "$ADMIN"
```

To configure a lending market, set `COLLATERAL_TOKEN` and `DEBT_TOKEN` to **distinct** testnet token contract IDs. Set `PRIMARY_ORACLE` to a deployed feed that implements `latest_price(asset) -> (i128, u64)` for both assets, using the contract’s price scale and Unix timestamps. No oracle deployment is supplied here. The threshold below is an example policy of 80%.

```sh
stellar contract invoke --id "$LOAN_ID" --network testnet --source tv-admin -- \
  set_market --admin "$ADMIN" --collateral_token "$COLLATERAL_TOKEN" \
  --debt_token "$DEBT_TOKEN" --liq_threshold_bps 8000
stellar contract invoke --id "$LOAN_ID" --network testnet --source tv-admin -- \
  set_oracles --admin "$ADMIN" --primary "$PRIMARY_ORACLE"
```

### Deploy settlement once the build is restored

This walkthrough targets a disposable testnet instance. The current settlement initializer can overwrite existing configuration. Review initialization before using assets of value. After restoring the build, compare the generated contract interface to the arguments below.

```sh
cargo build --release --locked --target wasm32v1-none -p tradevera-contracts
stellar contract info interface --wasm "$OUT/tradevera_contracts.wasm"
stellar contract optimize --wasm "$OUT/tradevera_contracts.wasm"
SETTLEMENT_ID=$(stellar contract deploy --network testnet --source tv-admin \
  --wasm "$OUT/tradevera_contracts.optimized.wasm")
settle() {
  signer=$1
  shift
  stellar contract invoke --id "$SETTLEMENT_ID" --network testnet --source "$signer" -- "$@"
}
settle tv-admin init --admin "$ADMIN"
settle tv-admin add_allowed_token --token "$TOKEN"
```

### Create, fund and confirm

The ordinary `create_shipment` path transfers tokens during creation. Use a fresh shipment ID for each run. The amounts below are **base units**. Milestones start in `Pending`. The buyer funds 10,000 units in a single token. The supplier receives 2,500, 5,000 and 2,500 units on the immediate-release path. There are no optional fees or additional deposits in this example.

<details>
<summary>Construct the milestone vector and the complete ShipmentOptions argument</summary>

```sh
MILESTONES=$(jq -nc '
  def milestone($name; $weight): {
    name: $name, payment_percent: $weight, proof_hash: "", status: "Pending",
    release_after_ledger: 0, proof_submitted_ledger: null,
    dispute_opened_ledger: null, not_before_ledger: 0, deadline_ledger: 0,
    penalty_bps_per_ledger: 0, token: null, logistics: null
  };
  [milestone("Dispatch"; 25), milestone("Transit"; 50), milestone("Delivery"; 25)]')
OPTIONS=$(jq -nc '{
  response_deadline: 0, penalty_bps: 0, milestone_mode: "Sequential",
  holdback_ledgers: 0, dispute_cooldown_ledgers: 0, late_penalty_bps_per_ledger: 0,
  auto_confirm_ledgers: 0, dispute_bond_amount: "0", dispute_bond_bps: 0,
  arbiter_fee_bps: 0, logistics_fee_bps: 0, supplier_collateral: "0",
  expires_at_ledger: null, metadata_hash: null, referrer: null, buyer_cancel_fee_bps: 0,
  early_bonus_pool: "0", review_window_ledgers: null, milestone_splits: [], deadlines: [],
  dispute_timeout_seconds: 0, default_resolution: "Buyer", backup_arbiter: null,
  confirmation_cooldown_ledgers: null, arbiter_panel: [], jurisdiction: null,
  grace_period_ledgers: 0, quality_grades: [], milestone_quantities: [],
  retainage_bps: 0, warranty_bps: 0, warranty_ledgers: 0, inspector: null,
  inspected_milestones: [], proof_submitters: [], require_dual_attestation: false,
  fund_from_vault: false, milestone_suppliers: [], refund_recipient: null,
  require_encrypted_evidence: false
}')
```

</details>

```sh
SHIPMENT_ID="demo-$(date +%s)"
settle tv-buyer create_shipment --shipment_id "$SHIPMENT_ID" \
  --buyers "$(jq -nc --arg b "$BUYER" '[$b]')" --supplier "$SUPPLIER" \
  --logistics "$LOGISTICS" --arbiter "$ARBITER" --token "$TOKEN" \
  --total_amount 10000 --milestones "$MILESTONES" --options "$OPTIONS"
```

For each milestone set the proof variable to its actual off-chain evidence digest or accepted reference. The following calls reproduce the README’s disputed-transit example. The final query should return a completed shipment under the stated assumptions.

```sh
proof() {
  settle "$1" submit_proof --caller "$2" --shipment_id "$SHIPMENT_ID" \
    --milestone_index "$3" --proof_hash "$4" --proof_type document
}
confirm() {
  settle tv-buyer confirm_milestone --buyer "$BUYER" \
    --shipment_id "$SHIPMENT_ID" --milestone_index "$1"
}
proof tv-supplier "$SUPPLIER" 0 "${DISPATCH_PROOF:?set dispatch evidence reference}"
confirm 0
proof tv-logistics "$LOGISTICS" 1 "${TRANSIT_PROOF:?set transit evidence reference}"
settle tv-buyer raise_dispute --buyer "$BUYER" --shipment_id "$SHIPMENT_ID" --milestone_index 1
settle tv-arbiter resolve_dispute --arbiter "$ARBITER" --shipment_id "$SHIPMENT_ID" \
  --milestone_index 1 --approve
proof tv-supplier "$SUPPLIER" 2 "${DELIVERY_PROOF:?set delivery evidence reference}"
confirm 2
settle tv-buyer get_shipment --shipment_id "$SHIPMENT_ID"
```

The current package name, Rust identifiers and existing event namespace are significant to clients. Derive bindings from the actual deployable WASM and verify the network and contract ID before decoding events. [Settlement source](../contracts/tradevera-contracts/src/lib.rs) · [Lending source](../contracts/loan_manager/src/lib.rs)

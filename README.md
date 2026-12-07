<h1 align="center">Tradevera</h1>
<p align="center"><strong>Shipment milestones settle in tokens on Stellar.</strong></p>
<p align="center">Soroban contracts for supply-chain escrow and a separate collateralized lending market.</p>
<p align="center">
  <img alt="Rust edition 2021" src="https://img.shields.io/badge/Rust-2021-80533b">
  <img alt="Stellar network" src="https://img.shields.io/badge/network-Stellar-414751">
  <img alt="Soroban SDK 22.0.11" src="https://img.shields.io/badge/Soroban_SDK-22.0.11-356756">
</p>
<p align="center">
  <a href="#settlement-example">Settlement example</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#contract-interfaces">Contract interfaces</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#documentation">Documentation</a>
</p>

## Overview

A buyer can fund a shipment before dispatch while giving the supplier access to the money in stages. The parties agree on milestone weights, an escrow token, a logistics provider and an arbiter. A supplier or designated submitter records a proof reference. Buyer confirmation releases the corresponding payment. A disputed milestone follows a separate decision path.

Tradevera records these decisions and transfers through Soroban contracts. Buyers, carriers and arbiters still establish what happened to the goods. The workspace also contains a lending pool with its own assets, administrator and risk parameters. Shipment escrow does not supply that pool.

> **Engineering status.** The Loan Manager builds to optimized WASM. The settlement crate currently fails to compile, including duplicate exports and missing storage types. The workspace test suite also fails during compilation. Settlement flows below describe the checked-in implementation. A successful end-to-end deployment, independent audit and measured coverage are unverified.

| Trade problem | Mechanism in the settlement source | Remaining dependency |
| --- | --- | --- |
| A supplier wants assurance of payment before dispatch | Creation funds escrow. Milestone weights divide the buyer’s commitment. | The buyer must hold a transferable asset acceptable to the supplier. |
| An advance exposes the buyer before delivery | Staged release limits how much leaves escrow at each decision. Optional advances change that exposure. | Parties choose commercially meaningful weights. |
| Dispatch and delivery evidence come from different parties | Per-milestone submitters, proof references, optional dual attestation and inspection gate confirmation. | A hash identifies evidence. The evidence must remain available and credible. |
| A late reviewer can delay payment | A configured review window permits a subsequent auto-confirmation claim. | A caller must submit the claim after the window. |
| Buyer and supplier disagree | A buyer can dispute submitted proof. The arbiter can accept it or require resubmission. | Arbiter selection, evidence quality and decision timing matter. |

## Settlement example

A buyer funds **10,000 base units** of one token for a shipment. The supplier handles dispatch, the carrier records transit evidence, and the buyer reviews delivery. Assume direct funding, a single supplier, 25/50/25 percentage weights, zero fees, and no advance, bond, collateral, holdback, penalty or finality delay.

| Action | Milestone weight | Paid to supplier | Goods escrow remaining |
| --- | ---: | ---: | ---: |
| Buyer creates and funds shipment | — | 0 | 10,000 |
| Supplier submits dispatch proof. Buyer confirms. | 25% | 2,500 | 7,500 |
| Logistics submits transit proof. Buyer disputes it. | 50% | 0 | 7,500 |
| Arbiter accepts the transit proof and resolves for the supplier. | Same milestone | 5,000 | 2,500 |
| Supplier submits delivery proof. Buyer confirms. | 25% | 2,500 | 0 |

The shipment completes with two milestones marked `Confirmed` and one marked `Resolved`. On the ordinary full-dispute rejection path, the milestone returns to `Pending` for fresh evidence and the contested amount stays in escrow. Partial disputes and timeout refunds have different accounting. [Settlement implementation](contracts/tradevera-contracts/src/lib.rs) · [Payment-weight examples](docs/completion-percentage.md)

## Architecture

```mermaid
flowchart TD
    People["Trading parties, arbiters and pool users"] --> Client["External client or Stellar CLI"]
    Client --> Auth["Account or wallet authorization"]
    subgraph Stellar["Stellar network"]
        Auth --> S["TradeVeraContract · shipments, escrow and disputes"]
        Auth --> L["LoanManagerContract · positions and liquidations"]
        S --> SD[("Shipment records and indexes")]
        L --> LD[("Market, balances and price history")]
        S --> T["External token contracts"]
        L --> T
        L --> O["External price oracles"]
        S --> E["Contract events"]
        L --> E
    end
    E --> I["External indexer or application"]
```

The two central contracts and their storage logic live here. The CLI, wallets, token issuers, oracle implementations and event consumers are external. A client submits a transaction and supplies the authorizations the invocation requires. Each contract owns its storage and calls token contracts to move balances. The diagram shows shared interface types without assuming that both contracts use the same asset or deployment.

### Settlement contract

`TradeVeraContract` stores participants, token, amount, released amount and a vector of `Milestone` records in a `Shipment`. `ShipmentOptions` controls ordering, dispute bonds, deadlines, fees and holdbacks. The normal path pulls the primary buyer’s tokens during creation. Other paths draw on a funded buyer vault or token allowance. Release can divide a payment among the supplier, logistics provider and fee recipients. Supplier collateral has separate lock, top-up and slash paths. An optional depeg guard calls an external feed’s `get_price(asset)`. Payout compliance can consult a registry’s `is_flagged(party)`. These interfaces differ from the lending price feed.

Most workflow logic, authorization, token calls and event emission are in one Rust file. Contract instance storage holds configuration. Persistent keys hold shipments, indexes and auxiliary records. Version-prefixed storage helpers coexist with direct key access in the contract. Integrators should check the actual read and write path for each field. [Contract and types](contracts/tradevera-contracts/src/lib.rs) · [Storage helpers](contracts/tradevera-contracts/src/storage.rs) · [Constants](contracts/tradevera-contracts/src/constants.rs)

### Loan Manager

`LoanManagerContract` configures one collateral/debt token pair per instance. Liquidity providers deposit the debt token. A borrower posts collateral, then calls `borrow`. The contract checks available liquidity and values both sides of the proposed position. It transfers debt tokens only when collateral value multiplied by the configured threshold covers the resulting debt value.

If a position falls below threshold, a liquidator repays debt and receives collateral. The liquidation planner caps the incentive and supports partial repayment toward a 1.1 target health factor. When collateral is exhausted, remaining bad debt can reduce depositor balances proportionally. The pool uses persistent keys for its `Market`, user `Position` records, depositor balances and price observations. It publishes liquidity, borrowing, liquidation and loss events. [Pool entry points](contracts/loan_manager/src/lib.rs) · [Position and market storage](contracts/loan_manager/src/storage.rs) · [Liquidation math](contracts/loan_manager/src/liquidation.rs) · [Oracle client](contracts/loan_manager/src/oracle.rs)

### Successful settlement

```mermaid
sequenceDiagram
    actor B as Buyer
    actor P as Supplier or logistics
    participant S as Settlement
    participant T as Token
    B->>S: create_shipment
    S->>B: require_auth for listed buyers
    S->>T: transfer primary buyer funds to escrow
    S-->>B: Shipment ID
    loop Each milestone, immediate release
        P->>S: submit_proof with authorized caller
        B->>S: confirm_milestone with buyer authorization
        S->>T: transfer milestone payment to supplier
        S->>S: Record release and check remaining milestones
    end
    B->>S: get_shipment
    S-->>B: Shipment with status Completed
```

Proof submission records evidence and its type. The plain single-buyer path needs a separate confirmation to pay. The source checks milestone status before release and checks all milestones before marking the shipment complete.

<details>
<summary><strong>Shipment, milestone and dispute state machines</strong></summary>

#### Shipment

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Completed : All milestones Confirmed or Resolved
    Active --> Cancelled : Eligible cancellation or recovery
    Active --> Expired : Deadline refund
```

These are terminal shipment statuses for the ordinary trade lifecycle. Buyer cancellation, supplier cancellation after a response deadline, and buyer deadline refunds have different eligibility and payout rules. Passing a deadline alone does not execute a transfer.

#### Milestone

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> ProofSubmitted : Authorized proof
    ProofSubmitted --> ProofSubmitted : Correct proof
    ProofSubmitted --> Confirmed : Confirm and pay
    ProofSubmitted --> ConfirmedHeld : Confirm with holdback
    ConfirmedHeld --> Confirmed : Release when eligible
    ProofSubmitted --> Disputed : Buyer challenges proof
    Disputed --> Pending : Full proof rejection
    Disputed --> Resolved : Final ruling or timeout
    Disputed --> ResolvedPendingFinality : Delayed supplier award
    ResolvedPendingFinality --> Resolved : Finalize
```

Sequential mode checks the preceding milestone before accepting the next proof. Parallel mode permits independent review. `ConfirmedHeld` and `ResolvedPendingFinality` distinguish a decision from a completed release.

#### Dispute

```mermaid
stateDiagram-v2
    ProofSubmitted --> Disputed : raise_dispute
    Disputed --> Pending : Reject full proof
    Pending --> ProofSubmitted : Submit again
    Disputed --> Resolved : Immediate award or eligible timeout
    Disputed --> ResolvedPendingFinality : Award with delay
    ResolvedPendingFinality --> Resolved : finalize_dispute_resolution
    ResolvedPendingFinality --> Disputed : Eligible appeal
    Resolved --> Disputed : Eligible appeal on active shipment
```

Disputes reuse milestone states. A configured timeout applies the shipment’s default resolution. Appeals require an active shipment, a recorded ruling, an enabled window and a distinct arbiter. A buyer or supplier can appeal once under those checks. Panel voting and mediated settlements add decision paths. [Dispute entry points](contracts/tradevera-contracts/src/lib.rs)

</details>

## Contract interfaces

The tables cover the principal operations. Soroban supplies `Env`. Addresses in a request identify participants, while `require_auth` and stored role or shipment checks determine who can act.

| Settlement operation | Authorized actor or condition | Important inputs → result |
| --- | --- | --- |
| `init`, `add_allowed_token` | Supplied admin signs initialization. Stored admin signs token changes. | Admin address → configuration. Token address → allowed asset. |
| `create_shipment` | Ordinary path requires all listed buyers. Supplier also signs for required collateral. | ID, parties, token, amount, milestones, options → funded shipment ID. |
| `submit_proof`, `correct_proof` | Designated submitter, or supplier/logistics under default rules. Correction checks original submitter. | ID, index, proof reference and type → recorded evidence. |
| `inspector_sign_off`, `confirm_milestone` | Assigned inspector signs inspection. Buyer, eligible delegate or configured co-buyer follows confirmation rules. | ID and index → inspection record, payout or held amount. |
| `submit_oracle_attestation`, `confirm_milestone_signed` | Registered group oracle or relayer carrying a buyer-signed confirmation, respectively. | Shipment and milestone plus attestation or signature → evidence counted or confirmation processed. |
| `release_held_payment`, `claim_auto_confirmation` | Callable when the applicable state and ledger conditions hold. | ID and index → eligible payment. |
| `raise_dispute`, `resolve_dispute` | Buyer opens the ordinary dispute. Assigned arbiter rules. | ID and index → dispute. Approval flag and optional reason → resolution path. |
| `cast_dispute_vote`, `propose_mediation` | Assigned panel member votes. Assigned mediator can propose terms for the parties’ acceptance. | Disputed milestone and decision → recorded vote or proposal. |
| `top_up_collateral`, `post_surety_collateral` | Supplier or approved surety signs the respective deposit. | Shipment and amount → additional collateral. |
| `pause`, `set_operation_paused` | Pauser role for global pause. Stored admin for per-operation changes. | Global flag or operation selector → restricted execution. |
| `set_fee_config`, `upgrade` | Fee authority sets fees. Stored admin upgrades until upgrade multisig is configured. | Fee and treasury or WASM hash → updated policy or code. |
| `get_shipment` | Public query. | Shipment ID → `Shipment`. |

The stored settlement admin satisfies the role checks. Delegated roles include `Pauser`, `FeeManager`, `ComplianceOfficer` and `ArbiterManager`. Token and participant lists, shipment holds and payout compliance checks can restrict an otherwise authorized operation. Observers and off-chain consumers can follow public state and events. [Governance reference](docs/admin.md) · [Queries](docs/queries.md)

| Lending operation | Authorized actor | Important inputs → result |
| --- | --- | --- |
| `init`, `set_market`, `set_oracles` | Initial admin signs once. Stored admin signs configuration. | Token pair, liquidation threshold and feed addresses → market configuration. |
| `deposit`, `withdraw` | Liquidity provider | Debt-token amount → updated deposit balance, subject to available liquidity. |
| `deposit_collateral`, `borrow`, `repay` | Position owner | Amount → collateral or debt change and corresponding token transfer. |
| `withdraw_collateral` | Position owner | Amount → collateral returned subject to health checks. |
| `liquidate` | Signing liquidator distinct from borrower | Borrower and repayment mode/amount → `LiquidationResult`. |
| `health_factor`, `get_position` | Public queries | User → health numerator/denominator or collateral and debt. |
| `pause`, `unpause` | Stored lending admin | Toggle lending operation controls. |

## Security and trust model

| Decision | Enforcement in source | Consequence for operators |
| --- | --- | --- |
| Separate payment eligibility from transfer | The confirmation path checks active shipment, proof status and configured holds. `all_milestones_done` accepts only `Confirmed` or `Resolved`. | Track both milestone state and remaining escrow. Approval alone can leave funds held. [Settlement](contracts/tradevera-contracts/src/lib.rs) |
| Bound financial operations | Creation validates percentage totals. Release builds enable overflow checks. Lending math also uses saturating operations and integer division. | Rounding, unit conventions and optional payout paths require separate invariant tests. [Workspace profiles](Cargo.toml) · [Liquidation math](contracts/loan_manager/src/liquidation.rs) |
| Separate roles and upgrades | Settlement supports scoped roles, direct admin upgrades and a multisig upgrade path. Its public `migrate` writes a schema version. | A version update alone does not convert old records. Settlement `init` lacks the one-time guard present in lending. Treat initialization and upgrade review as release blockers. [Settlement](contracts/tradevera-contracts/src/lib.rs) · [Lending](contracts/loan_manager/src/lib.rs) |
| Validate direct prices | Lending calls `latest_price(asset)` on primary then secondary feeds. Direct answers must be positive, at most 300 seconds old and at most 60 seconds ahead. | The fallback TWAP depends on observation history and can extrapolate the last price. Oracle operators and asset price scales remain trust dependencies. [Oracle](contracts/loan_manager/src/oracle.rs) · [Thresholds](contracts/loan_manager/src/constants.rs) |
| Keep ledger records accessible | Storage helpers extend TTL on selected writes. Persistent entries can archive. | Plan for monitoring and restoration. Token custody, shipment metadata and index entries have distinct storage lifetimes. [TTL guide](docs/storage-ttl.md) |
| Expose settlement decisions | Lifecycle events use a stable two-topic namespace. Other events have operation-specific payloads. Failures include panics and typed contract errors. | An indexer should track contract ID, topics and payload schema. Use the source for events missing from the catalogue. [Event reference](docs/events.md) |

The token contract controls asset transfers. Issuer restrictions can affect payout or redemption. The chain cannot establish physical delivery, the truth of an inspection, or the commercial value of collateral. Administrators choose configuration and external dependencies. Arbiters decide contested facts. Pool depositors bear residual credit losses.

## Repository map

```text
Cargo.toml / Cargo.lock                Workspace, release profiles and pinned dependencies
contracts/
  tradevera-contracts/
    src/lib.rs                         Settlement ABI, state types and most business logic
    src/constants.rs, storage.rs       Limits, storage helpers and indexes
    src/test*.rs, property_tests.rs    Fixtures, scenario tests and properties
    tests/                             Integration tests and expected snapshots
    proptest-regressions/              Saved property-test seeds
    Makefile                           Build, optimize and testnet deployment targets
  loan_manager/
    src/lib.rs                         Pool administration and token operations
    src/storage.rs, constants.rs       Persistent market data and limits
    src/oracle.rs, liquidation.rs      Price selection and liquidation planning
    src/test*.rs, fuzz_tests.rs        Unit tests and randomized invariant checks
    proptest-regressions/, Makefile    Saved cases and developer commands
.github/workflows/ci.yml               Host build and workspace tests
docs/                                  Contract references and developer guides
deny.toml / tarpaulin.toml             Dependency policy and coverage configuration
```

| Boundary | Data exchanged |
| --- | --- |
| Settlement ↔ token contract | Authorized deposits, payouts, refunds and collateral in token base units. |
| Loan Manager ↔ tokens and oracles | Collateral/debt transfers and timestamped prices. The pool maintains its own ledger. |
| Client ↔ either contract | Signed calls, public queries and events. No companion wallet, backend, oracle service or indexer ships in this workspace. |

## Getting started

Use stable Rust with Cargo, the `wasm32v1-none` target, and Stellar CLI for WASM tooling. Both crates use Rust 2021 and the lockfile selects Soroban SDK 22.0.11. The SDK declares Rust 1.84 as its minimum. The workspace has no pinned Rust toolchain. Verification used Rust 1.98.0 and Stellar CLI 28.0.0. [Stellar environment setup](https://developers.stellar.org/docs/build/smart-contracts/getting-started/setup)

```sh
git clone https://github.com/soniasewuese/Tradevera-contracts.git tradevera-contracts
cd tradevera-contracts
rustup target add wasm32v1-none
rustup component add rustfmt clippy
cargo fetch --locked
cargo metadata --locked --no-deps --format-version 1
cargo build --workspace --locked
cargo build --release --locked --target wasm32v1-none -p loan_manager
cargo build --release --locked --target wasm32v1-none -p tradevera-contracts
stellar contract build --locked --package loan_manager --optimize
```

Run the package commands independently while settlement compilation is blocked. The default Cargo output directory for these WASMs is `target/wasm32v1-none/release/` at the workspace root. Rust maps the hyphenated settlement package name to `tradevera_contracts.wasm`. The lending Makefile currently assumes a crate-local target directory. Use the workspace-root commands above.

**Local development and testnet.** The local fixtures use `Env::default()`, generated addresses and an in-memory Stellar Asset Contract. They require no funded account. For deployment, token configuration and a complete shipment invocation with structured arguments, see the [CLI walkthrough](docs/contract-walkthrough.md).

## Testing and quality

| Suite | What it exercises |
| --- | --- |
| [Shared fixtures](contracts/tradevera-contracts/src/test_common.rs) and [arbiter tests](contracts/tradevera-contracts/src/test_arbiter_security.rs) | Generated-client calls, signer identity and rejection paths. Many fixtures mock all host authorizations. Testing the caller’s role and testing the actual signature tree are separate concerns. |
| [Property tests](contracts/tradevera-contracts/src/property_tests.rs) and [random operation sequences](contracts/tradevera-contracts/src/test_chaos.rs) | Model transitions, resubmission, released amount bounds and reconciliation of the contract token balance against active shipments in the tested configuration. |
| [Integration tests](contracts/tradevera-contracts/tests) | Serialized lifecycle/cancellation snapshots and storage TTL regression cases. |
| [Loan tests](contracts/loan_manager/src/test.rs) and [liquidation properties](contracts/loan_manager/src/fuzz_tests.rs) | Oracle fallback, threshold boundaries, liquidation sizing and generated cases for repayment and seizure limits. Saved seeds allow regressions to be replayed. |

```sh
cargo test --workspace --locked
cargo test -p tradevera-contracts --lib property_tests
cargo test -p tradevera-contracts --test test_snapshots
cargo test -p tradevera-contracts --test test_ttl_regression
cargo test -p loan_manager fuzz_tests
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked
```

GitHub Actions runs `cargo build --all` and `cargo test --all` on pull requests and pushes to `main`. The checked-in workflow has no deployment, lint or coverage job. The component tests above identify intended coverage. Current source and test compilation errors prevent a passing workspace run. [CI workflow](.github/workflows/ci.yml)

## Stellar integration

A client can use one Soroban invocation to couple a milestone state change with transfers under the Stellar token interface. Wallets authorize participants, while auditors and indexers can reconstruct decisions from contract events and query outstanding state. For cross-border trade, the parties must agree on the specific asset issuer, base units and redemption arrangements. The repository supplies no exchange, fiat off-ramp or issuer partnership.

## Documentation

| Subject | Resource |
| --- | --- |
| Developer operations | [Build and testnet interaction](docs/contract-walkthrough.md) · [Test organization](docs/testing.md) |
| Administration | [Roles, configuration and upgrades](docs/admin.md) |
| Accounting and storage | [Completion weights and rounding](docs/completion-percentage.md) · [TTL and archival](docs/storage-ttl.md) |
| Integration | [Queries and pagination](docs/queries.md) · [Event topics and payloads](docs/events.md) · [Error catalogue](docs/errors.md) |

The catalogues are secondary references. For example, the error guide describes an initialization guard that the settlement entry point currently lacks, and the event reference omits some emitted topics.

## Roadmap and contribution

| Stage | Evidence or next milestone |
| --- | --- |
| Present in source | Escrow funding, milestone review, arbitration, optional collateral, governance, and a separate lending market. The lending release WASM builds and optimizes locally. |
| Immediate engineering priorities | Reconcile duplicate settlement exports and missing storage types, repair malformed test fixtures and lending client/API mismatches, and review initialization before validating a fresh deployment. |
| Proposed enhancements | Versioned client bindings from a buildable ABI, fee-inclusive and multi-asset reconciliation tests, measured resource budgets, and an independent review of custody and upgrade paths. These are proposals without an approved delivery schedule. |

For a contribution, choose one flow, reproduce its current behavior and identify the owning contract. Keep storage and event compatibility explicit. Add a focused fixture or property for changes to permissions, rounding, payouts or state transitions. Run the package test and workspace checks above. In a pull request, include the command, observed result, and any existing failure that prevents verification.

**Project identifiers and license.** Tradevera is the public name. The settlement Rust type is `TradeVeraContract`. The `chainsettle` event namespace and `chainsettle-confirm-v1` signing domain remain compatibility identifiers. The clone command uses the configured Git origin. No project license file or Cargo package license declaration is present. The license list in [deny.toml](deny.toml) governs dependency checks.

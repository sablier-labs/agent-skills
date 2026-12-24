# Sablier BTT Conventions

This reference contains Sablier-specific BTT examples and conventions that extend the generic patterns in the main
skill.

## Sablier Test Directory Structure

Trees live at `tests/integration/concrete/{function-name}/{functionName}.tree`. Packages that split tests by contract or
model add one directory level, as Lockup does.

```
lockup/tests/integration/concrete/
├── lockup/
│  └── withdraw/
│     ├── withdraw.tree
│     └── withdraw.t.sol
├── lockup-linear/
│  └── create-with-timestamps-ll/
│     ├── createWithTimestampsLL.tree
│     └── createWithTimestampsLL.t.sol
└── ...
```

## Sablier Terminology (few examples)

| Concept              | BTT Branch                  |
| -------------------- | --------------------------- |
| Stream doesn't exist | `given null`                |
| Stream exists        | `given not null`            |
| Stream depleted      | `given DEPLETED status`     |
| Stream not depleted  | `given not DEPLETED status` |
| Stream cancelable    | `given cancelable stream`   |
| Caller is sender     | `when caller sender`        |
| Caller is recipient  | `when caller recipient`     |
| Caller is unknown    | `when caller unknown`       |

## Sablier Happy Path Examples

### Flow Withdraw

```
└── it should make the withdrawal
   ├── it should reduce the stream balance by the withdrawn amount
   ├── it should reduce the aggregate amount by the withdrawn amount
   ├── it should update snapshot debt
   ├── it should update snapshot time to current time
   └── it should emit {Transfer}, {WithdrawFromFlowStream} and {MetadataUpdate} events
```

### Lockup Withdraw

```
└── it should make the withdrawal
   ├── it should mark the stream as depleted
   ├── it should make the stream not cancelable
   ├── it should update the withdrawn amount
   ├── it should reduce the aggregate amount
   └── it should emit {Transfer}, {WithdrawFromLockupStream} and {MetadataUpdate} events
```

### Lockup Cancel

```
└── it should cancel the stream
   ├── it should mark the stream as canceled
   ├── it should make the stream not cancelable
   ├── it should set the refunded amount
   ├── it should refund the sender
   ├── it should reduce the aggregate amount
   ├── it should emit {Transfer} event
   └── it should emit {CancelLockupStream} event
```

### Airdrop Claim

```
└── it should claim
   ├── it should mark the index as claimed
   ├── it should create the lockup stream
   └── it should emit a {ClaimLLWithVesting} event
```

## Sablier State Condition Order

For Sablier streams, typical guard condition order:

```
FunctionName_Integration_Concrete_Test
├── when delegate call
│  └── it should revert
└── when no delegate call
   ├── given null
   │  └── it should revert
   └── given not null
      ├── given DEPLETED status
      │  └── it should revert
      └── given not DEPLETED status
         ├── when caller unknown
         │  └── it should revert
         └── when caller authorized
            └── ...
```

## Sablier Model-Specific Trees

When testing model-specific behavior (Linear, Dynamic, Tranched):

```
StreamedAmountOf_Integration_Concrete_Test
├── given linear model
│  ├── when current time before cliff
│  │  └── it should return zero
│  └── when current time after cliff
│     └── it should return correct streamed amount
├── given dynamic model
│  └── ...
└── given tranched model
   └── ...
```

### Price Gated (LPG) Model

LPG streams unlock tokens based on a target price via Chainlink oracle. Tests live in their own directory
`lockup-price-gated/` and use `_Lockup_PriceGated_` naming convention.

LPG-specific BTT terminology:

| Concept                | BTT Branch                           |
| ---------------------- | ------------------------------------ |
| Price below target     | `when latest price below target`     |
| Price not below target | `when latest price not below target` |
| End time in future     | `given end time in future`           |
| End time not in future | `given end time not in future`       |

LPG Withdraw happy path:

```
Withdraw_Lockup_PriceGated_Integration_Concrete_Test
├── given end time in future
│  ├── when latest price below target
│  │  └── it should revert
│  └── when latest price not below target
│     ├── when amount less than deposit
│     │  └── it should revert
│     └── when amount equals deposit
│        ├── it should make the withdrawal
│        ├── it should mark the stream as depleted
│        └── it should emit {WithdrawFromLockupStream} and {MetadataUpdate} events
└── given end time not in future
   ├── it should make the withdrawal
   ├── it should mark the stream as depleted
   └── it should emit {WithdrawFromLockupStream} and {MetadataUpdate} events
```

## Running Bulloak in Sablier Repos

```bash
# Check that all trees in a monorepo package match their tests
just <package>::test-bulloak

# Scaffold a new test. Do not add `-f`, which discards implemented test bodies
bulloak scaffold -w --skip-modifiers --format-descriptions flow/tests/integration/concrete/withdraw/withdraw.tree
```

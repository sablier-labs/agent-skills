# Initial Setup

Create initial setup for deployed contracts. Includes Init scripts for Flow/Lockup and campaign creation for Airdrops.

## Prerequisites

| Requirement         | Source                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------- |
| Protocol address    | From deployment step                                                                              |
| ERC20 token address | Ask user (must have mintable token or sufficient balance) or use the one deployed as ERC20 Faucet |
| PRIVATE_KEY         | Load from `.env` via `source .env`, with `ETH_FROM` set to its address                            |
| MNEMONIC            | Lockup Init only. Must be in `.env`, with its index 0 address funded for gas                      |
| RPC                 | Configured in `foundry.toml`                                                                      |

For Lockup, skip steps 1–3. Its Init script mints tokens directly to the broadcaster. Verify that the token allows
that account to mint before continuing.

## Step 1: Get Deployer Address

```bash
cast wallet address --private-key $PRIVATE_KEY
```

## Step 2: Check ERC20 Balance

```bash
# Check token balance (returns raw wei)
cast call <TOKEN_ADDRESS> "balanceOf(address)(uint256)" <DEPLOYER_ADDRESS> --rpc-url <chain_name>

# Convert to human readable
cast --to-unit $(cast call <TOKEN_ADDRESS> "balanceOf(address)(uint256)" <DEPLOYER_ADDRESS> --rpc-url <chain_name>) ether
```

Required: ~1,000,000 tokens (1e24 wei for 18 decimal token)

## Step 3: Mint Tokens (if needed)

```bash
cast send <TOKEN_ADDRESS> "mint(address,uint256)" <DEPLOYER_ADDRESS> 1000000000000000000000000 \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY
```

## Step 4: Run Init Script

### Flow Protocol

```bash
FOUNDRY_PROFILE=optimized forge script scripts/solidity/Init.s.sol:Init \
  --broadcast \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY \
  --sig "run(address,address)" \
  <FLOW_ADDRESS> \
  <TOKEN_ADDRESS> \
  -vvv
```

**What Init.s.sol does (Flow):**

1. Approves Flow contract for token spending
2. Creates 10 streams with rates 0.0000001 → 0.000001 tokens/sec
3. Deposits 2 tokens into stream #1
4. Pauses streams #2 and #3
5. Refunds 0.1 tokens from stream #1
6. Restarts stream #3 with new rate
7. Voids stream #10

### Lockup Protocol

```bash
MNEMONIC="${MNEMONIC:?Load the intended Lockup mnemonic first}" \
ETH_FROM=0x0000000000000000000000000000000000000000 \
FOUNDRY_PROFILE=optimized forge script scripts/solidity/Init.s.sol:Init \
  --broadcast \
  --rpc-url <chain_name> \
  --sig "run(address,address)" \
  <LOCKUP_ADDRESS> \
  <TOKEN_ADDRESS> \
  -vvv
```

Lockup Init uses mnemonic index 0 for the broadcaster and index 1 for the recipient. Load the intended mnemonic into
the shell beforehand. The command stops if it is missing or empty to prevent fallback to a public test mnemonic.

Keep the inline zero address. Forge can reload an unset `ETH_FROM` from `.env`. The inline value takes precedence,
so `BaseScript` derives the broadcaster from `MNEMONIC` and remembers the signing key. Omit `--private-key`.

**What Init.s.sol does (Lockup):**

1. Mints the tokens to the broadcaster and approves the Lockup contract
2. Creates 7 Linear streams with different cliffs and durations
3. Renounces stream #5 and cancels stream #6
4. Creates one Dynamic stream and one Tranched stream

## Notes

- **Idempotency warning:** Re-running will fail if streams already modified (paused/voided)
- Check the actual script for exact signature if it differs

## Airdrops Protocol

Airdrops uses campaign creation scripts instead of Init scripts.

### Campaign Scripts

| Script                      | Function Signature                                                         | Description            |
| --------------------------- | -------------------------------------------------------------------------- | ---------------------- |
| `CreateMerkleInstant.s.sol` | `run(SablierFactoryMerkleInstant factory)`                                 | Instant token airdrops |
| `CreateMerkleLL.s.sol`      | `run(SablierFactoryMerkleLL factory, ISablierLockup lockup, IERC20 token)` | Linear vesting         |
| `CreateMerkleLT.s.sol`      | `run(SablierFactoryMerkleLT factory, ISablierLockup lockup, IERC20 token)` | Tranched vesting       |
| `CreateMerkleVCA.s.sol`     | `run(SablierFactoryMerkleVCA factory)`                                     | VCA vesting            |
| `CreateMerkleExecute.s.sol` | `run(SablierFactoryMerkleExecute factory)`                                 | Execute on claim       |

### Pre-Deployment Configuration

Edit the script to set campaign parameters:

```solidity
// Required for all campaigns
params.campaignName = "Campaign Name";
params.campaignStartTime = uint40(block.timestamp);
params.claimType = ClaimType.DEFAULT; // or ATTEST, EXECUTE
params.expiration = uint40(block.timestamp + 30 days);
params.initialAdmin = <ADMIN_ADDRESS>;
params.ipfsCID = "QmbWqxBEKC3P8tqsKc98xmWNzrzDtRLMiMPL8wBuTGsMnR";
params.merkleRoot = 0x0000000000000000000000000000000000000000000000000000000000000000;
params.token = IERC20(<TOKEN_ADDRESS>);

// MerkleLL only:
params.granularity = 0; // 0 = sentinel for 1 second
```

**Notes:**

- For LL/LT campaigns, token is passed as function argument, not in params.
- All campaigns require `ClaimType` (DEFAULT, ATTEST, or EXECUTE) which controls which claim functions are enabled.
- MerkleLL campaigns require `granularity` (uint40) for configurable unlock step sizes (aligns with Lockup v4.0).
- MerkleVCA: `aggregateAmount` is set in `ConstructorParams`, not as a separate function argument.
- MerkleExecute: requires `selector` (bytes4) and `target` (address) for the function to call on claim.

### Deploy Campaign

#### MerkleInstant / MerkleVCA (factory-only args)

```bash
FOUNDRY_PROFILE=optimized forge script scripts/solidity/CreateMerkleInstant.s.sol:CreateMerkleInstant \
  --broadcast \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY \
  --sig "run(address)" \
  <FACTORY_ADDRESS> \
  -vvv
```

#### MerkleLL / MerkleLT (factory + lockup + token args)

```bash
FOUNDRY_PROFILE=optimized forge script scripts/solidity/CreateMerkleLL.s.sol:CreateMerkleLL \
  --broadcast \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY \
  --sig "run(address,address,address)" \
  <FACTORY_ADDRESS> \
  <LOCKUP_ADDRESS> \
  <TOKEN_ADDRESS> \
  -vvv
```

### Verify Campaign Contracts

Campaigns are created via factory (CREATE2). Follow
[Factory-Created Contract Verification](./deploy.md#factory-created-contract-verification-campaigns).

### Notes

- Scripts have hardcoded dummy parameters (merkleRoot, IPFS CID) for testing
- For production, update merkleRoot with actual Merkle tree root
- Campaign addresses returned in broadcast JSON `returns` field

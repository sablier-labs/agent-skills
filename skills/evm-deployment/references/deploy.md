# Deploy Contracts

## Prerequisites

Gather before deployment:

| Requirement        | How to Check/Get                                          |
| ------------------ | --------------------------------------------------------- |
| Chain ID           | Ask user if unknown                                       |
| Deployment type    | `deterministic` (CREATE2) or `non-deterministic` (CREATE) |
| PRIVATE_KEY        | Must be in `.env`, load with `source .env`                |
| ETH_FROM           | Address of `PRIVATE_KEY`, also in `.env`                  |
| RPC endpoint       | Must exist in `foundry.toml` under `[rpc_endpoints]`      |
| Explorer URL       | Ask user (prefer Etherscan-compatible)                    |
| @sablier/evm-utils | Run `bun install` to ensure latest                        |

`BaseScript` broadcasts from `ETH_FROM`. When it is unset, the script uses `MNEMONIC` and then a public test mnemonic.
It never reads `PRIVATE_KEY`, which only signs through `--private-key`.

## RPC Configuration

If RPC not in `foundry.toml` (`foundry.base.toml` in the EVM monorepo), configure it:

### Option 1: Routemesh (preferred)

```bash
# Construct URL
RPC_URL="https://direct.routeme.sh/rpc/<CHAIN_ID>/${ROUTEMESH_API_KEY}"

# Test connectivity using deployer address
cast balance $(cast wallet address --private-key $PRIVATE_KEY) --ether --rpc-url $RPC_URL
```

### Option 2: Chainlist.org (fallback)

Search https://chainlist.org/ and test the RPC:

```bash
cast balance $(cast wallet address --private-key $PRIVATE_KEY) --ether --rpc-url $RPC_URL
```

### Add to foundry.toml

Add alphabetically under `[rpc_endpoints]`:

```toml
<chain_name> = "<RPC_URL>"
```

## Deployment Commands

### Deterministic (CREATE2) - preferred

```bash
FOUNDRY_PROFILE=optimized forge script \
  scripts/solidity/<DETERMINISTIC_SCRIPT> \
  --broadcast \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY \
  --sig "run()" \
  -vvv
```

### Non-deterministic (CREATE)

```bash
FOUNDRY_PROFILE=optimized forge script \
  scripts/solidity/<NON_DETERMINISTIC_SCRIPT> \
  --broadcast \
  --rpc-url <chain_name> \
  --private-key $PRIVATE_KEY \
  --sig "run()" \
  -vvv
```

### Script Names by Protocol

| Protocol | Deterministic                               | Non-deterministic              |
| -------- | ------------------------------------------- | ------------------------------ |
| Utils    | See [Comptroller Proxy](#comptroller-proxy) | `DeployComptrollerProxy.s.sol` |
| Utils    | `DeployDeterministicERC20Faucet.s.sol`      | `DeployERC20Faucet.s.sol`      |
| Flow     | `DeployDeterministicProtocol.s.sol`         | `DeployProtocol.s.sol`         |
| Lockup   | `DeployDeterministicProtocol.s.sol`         | `DeployProtocol.s.sol`         |
| Airdrops | `DeployDeterministicFactories.s.sol`        | `DeployFactories.s.sol`        |
| Bob      | `DeployDeterministicBob.s.sol`              | `DeployBob.s.sol`              |
| Bob      | `DeployDeterministicEscrow.s.sol`           | `DeployEscrow.s.sol`           |

The Escrow scripts take the initial trade fee. Use `--sig "run(uint256)" <INITIAL_TRADE_FEE>` for them.

### Verification Flags

#### Etherscan-compatible (preferred)

For chains supported by Etherscan, append to the deploy command:

```bash
  --verify \
  --verifier etherscan \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

If Foundry does not support the chain natively, verify after deployment with the
[Etherscan V2 API](#method-2-etherscan-v2-api-for-unsupported-chains).

#### Routescan-compatible

Avalanche and Chiliz use Routescan, which accepts the Etherscan verifier. Append these flags to the deploy command.

```bash
  --verify \
  --verifier etherscan \
  --verifier-url "https://api.routescan.io/v2/network/mainnet/evm/<CHAIN_ID>/etherscan/api" \
  --etherscan-api-key "verifyContract"
```

#### Blockscout-compatible

For chains using Blockscout explorers, append to the deploy command:

```bash
  --verify \
  --verifier blockscout \
  --verifier-url "<VERIFIER_URL>" \
  --etherscan-api-key "verifyContract"
```

Or verify after deployment:

```bash
FOUNDRY_PROFILE=optimized forge verify-contract \
  <CONTRACT_ADDRESS> <CONTRACT_NAME> \
  --verifier blockscout \
  --verifier-url "<VERIFIER_URL>" \
  --etherscan-api-key "verifyContract" \
  --watch
```

Known Blockscout chains:

| Chain     | Verifier URL                           |
| --------- | -------------------------------------- |
| lightlink | `https://phoenix.lightlink.io/api/`    |
| mode      | `https://explorer.mode.network/api/`   |
| morph     | `https://explorer-api.morphl2.io/api/` |
| sophon    | `https://explorer.sophon.xyz/api/`     |

Superseed uses Sourcify. Pass `--verifier sourcify --verifier-url "https://contracts.conduit.xyz"` without an API key.

For other verifiers: https://getfoundry.sh/forge/reference/verify-contract

## Deployed Contracts by Protocol

### Utils

| Contract           | Description               | Notes                                                                                                                |
| ------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| SablierComptroller | Core comptroller contract | Skip if already deployed, this can be verified through `getComptroller` in `BaseScript.sol` in `@sablier/evm-utils`. |
| ERC20 Faucet       | ERC20 token faucet        | Always deploy                                                                                                        |

#### Comptroller Proxy

Look up the chain in `getComptroller()` in `BaseScript.sol`, then pick the matching script.

| Configured Comptroller                | Script                                | Recipe                       |
| ------------------------------------- | ------------------------------------- | ---------------------------- |
| Canonical vanity address without code | `DeployVanityComptrollerProxy.s.sol`  | `just utils::deploy-vanity`  |
| Chain-specific address without code   | `DeployBespokeComptrollerProxy.s.sol` | `just utils::deploy-bespoke` |
| Already deployed proxy                | `ValidateExistingComptroller.s.sol`   | `just utils::use-existing`   |

The two deploy recipes broadcast. Confirm that the vanity address still has no code immediately before broadcasting.
Anyone can deploy that proxy first and initialize it with their own admin.

#### Comptroller Upgrade

To upgrade an existing Comptroller proxy to a new implementation, use `UpgradeComptrollerProxy.s.sol`. This script
deploys a new implementation and sets it on the existing proxy, with a storage layout collision check against the
previous version.

**Steps:**

1. **Flatten the previous Comptroller version** (e.g., v1.0 from `evm-utils` repo):

   ```bash
   forge flatten src/SablierComptroller.sol > SablierComptrollerV10.sol
   ```

2. **Place the flattened file** in `src/legacy/` directory of the current repo.

3. **Build and run the upgrade script**:

   ```bash
   just build
   forge script scripts/solidity/UpgradeComptrollerProxy.s.sol:UpgradeComptrollerProxy \
     --broadcast \
     --rpc-url <chain_name> \
     --private-key $PRIVATE_KEY \
     -vvv
   ```

The script will:

- Deploy a new `SablierComptroller` implementation
- Set it as the implementation of the existing proxy (via `Upgrades.upgradeProxy`)
- Perform storage layout comparison against `SablierComptrollerV10.sol:SablierComptroller`
- Return the new implementation address

**Note:** The `referenceContract` in the script must match the flattened file name. The script uses
`opts.unsafeAllow = "constructor"` to bypass the constructor check for the implementation.

### Flow

| Contract          | Description             | Notes                                          |
| ----------------- | ----------------------- | ---------------------------------------------- |
| FlowNFTDescriptor | NFT metadata renderer   | Skipped if in `FlowNFTDescriptorAddresses.sol` |
| SablierFlow       | Core streaming contract | Always deploy                                  |

### Lockup

| Contract            | Description             | Notes                                            |
| ------------------- | ----------------------- | ------------------------------------------------ |
| LockupNFTDescriptor | NFT metadata renderer   | Skipped if in `LockupNFTDescriptorAddresses.sol` |
| SablierLockup       | Core streaming contract | Always deploy                                    |
| SablierBatchLockup  | Batch operations        | Always deploy                                    |

### Airdrops

| Contract                    | Description                    | Notes         |
| --------------------------- | ------------------------------ | ------------- |
| SablierFactoryMerkleInstant | Merkle Instant airdrop factory | Always deploy |
| SablierFactoryMerkleLL      | Merkle LL airdrop factory      | Always deploy |
| SablierFactoryMerkleLT      | Merkle LT airdrop factory      | Always deploy |
| SablierFactoryMerkleVCA     | Merkle VCA airdrop factory     | Always deploy |
| SablierFactoryMerkleExecute | Merkle Execute airdrop factory | Always deploy |

### Bob

| Contract           | Description        | Notes                                     |
| ------------------ | ------------------ | ----------------------------------------- |
| SablierBob         | Bob contract       | Always deploy                             |
| SablierLidoAdapter | Lido yield adapter | Deployed with Bob on Ethereum and Sepolia |
| SablierEscrow      | Escrow contract    | Always deploy                             |

## Broadcast File Location

| Deployment Type   | Path Pattern                                                      |
| ----------------- | ----------------------------------------------------------------- |
| Deterministic     | `broadcast/<DETERMINISTIC_SCRIPT>/<CHAIN_ID>/run-latest.json`     |
| Non-deterministic | `broadcast/<NON_DETERMINISTIC_SCRIPT>/<CHAIN_ID>/run-latest.json` |

## Manual Verification

### Method 1: Forge CLI (preferred)

```bash
FOUNDRY_PROFILE=optimized forge verify-contract \
  <CONTRACT_ADDRESS> \
  src/<Contract>.sol:<Contract> \
  --rpc-url <chain_name> \
  --verifier etherscan \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

### Method 2: Etherscan V2 API (for unsupported chains)

When Foundry doesn't support the chain natively (e.g., "No known Etherscan API URL for chain X"):

```bash
FOUNDRY_PROFILE=optimized forge verify-contract \
  <CONTRACT_ADDRESS> \
  src/<Contract>.sol:<Contract> \
  --verifier etherscan \
  --verifier-url "https://api.etherscan.io/v2/api?chainid=<CHAIN_ID>" \
  --etherscan-api-key $ETHERSCAN_API_KEY \
  --watch
```

**Note:** Check supported chains at https://docs.etherscan.io/supported-chains

### Method 3: Standard JSON Input (manual fallback)

Generate the JSON:

```bash
FOUNDRY_PROFILE=optimized forge verify-contract \
  <CONTRACT_ADDRESS> \
  src/<Contract>.sol:<Contract> \
  --show-standard-json-input > <chain_name>_<Contract>.json
```

Then manually on the explorer:

1. Navigate to contract page on explorer
2. Click "Verify & Publish"
3. Compiler: from `foundry.toml` → `solc` field
4. License: BUSL-1.1
5. Method: Standard JSON Input
6. Upload generated JSON file
7. Submit

## Troubleshooting

### Bytecode Mismatch

If verification fails with "bytecode does not match":

1. **Check deployment commit** - Find in SDK broadcast JSON or deployment records
2. **Checkout exact commit**:
   ```bash
   git checkout <DEPLOYMENT_COMMIT>
   ```
3. **Reinstall dependencies**:
   ```bash
   bun install
   ```
4. **Rebuild**:
   ```bash
   FOUNDRY_PROFILE=optimized forge build
   ```
5. **Retry verification**

Root cause: `node_modules` drift from deployment state causes different compilation output.

### Proxy Pattern Verification (Comptroller)

Comptroller uses ERC1967 proxy pattern. Verify **both** contracts:

1. **Find addresses** in the `returns` field of the broadcast JSON, under `implementation` and `proxy`.

2. **Verify implementation**:

   ```bash
   FOUNDRY_PROFILE=optimized forge verify-contract \
     <IMPLEMENTATION_ADDRESS> \
     src/SablierComptroller.sol:SablierComptroller \
     --verifier etherscan \
     --verifier-url "https://api.etherscan.io/v2/api?chainid=<CHAIN_ID>" \
     --etherscan-api-key $ETHERSCAN_API_KEY \
     --watch
   ```

3. **Get the proxy constructor args** from its creation code, as shown in
   [Factory-Created Contract Verification](#factory-created-contract-verification-campaigns). The Comptroller scripts
   deploy the proxy through a one-time deployer contract.

4. **Verify proxy** (use node_modules path):

   ```bash
   FOUNDRY_PROFILE=optimized forge verify-contract \
     <PROXY_ADDRESS> \
     node_modules/@openzeppelin/contracts/proxy/ERC1967/ERC1967Proxy.sol:ERC1967Proxy \
     --verifier etherscan \
     --verifier-url "https://api.etherscan.io/v2/api?chainid=<CHAIN_ID>" \
     --etherscan-api-key $ETHERSCAN_API_KEY \
     --constructor-args <EXTRACTED_ARGS> \
     --watch
   ```

### Factory-Created Contract Verification (Campaigns)

Forge records the creation code of contracts deployed by another contract under `additionalContracts[].initCode`. The
constructor args follow the Solidity metadata hash in that code.

1. **Extract constructor args**:

   ```bash
   INIT_CODE=$(jq -r --arg address "<CONTRACT_ADDRESS>" '
     .transactions[].additionalContracts[]
     | select((.address | ascii_downcase) == ($address | ascii_downcase))
     | .initCode
   ' broadcast/<Script>/<CHAIN_ID>/run-latest.json)

   METADATA_END="64736f6c634300081d0033" # Solidity 0.8.29
   echo "0x${INIT_CODE##*$METADATA_END}"
   ```

   Metadata hash pattern: `64736f6c6343` = "solcC" + version bytes + `0033`

   - 0.8.29: `64736f6c634300081d0033`
   - 0.8.28: `64736f6c634300081c0033`

2. **Verify with extracted args**:

   ```bash
   FOUNDRY_PROFILE=optimized forge verify-contract \
     <CONTRACT_ADDRESS> \
     src/<Contract>.sol:<Contract> \
     --verifier etherscan \
     --verifier-url "https://api.etherscan.io/v2/api?chainid=<CHAIN_ID>" \
     --etherscan-api-key $ETHERSCAN_API_KEY \
     --constructor-args <EXTRACTED_ARGS> \
     --watch
   ```

**Note:** `--guess-constructor-args` doesn't work with custom `--verifier-url`.

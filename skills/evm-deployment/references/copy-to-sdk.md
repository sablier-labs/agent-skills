# Copy to SDK

Update SDK repository with deployment artifacts.

## Prerequisites

| Requirement     | How to Get                                 |
| --------------- | ------------------------------------------ |
| Chain ID        | From deployment step                       |
| Chain name      | SDK slug, e.g., `mainnet`, `base-sepolia`  |
| Deployment type | `deterministic` or `non-deterministic`     |
| SDK path        | Usually `../sdk` relative to protocol repo |
| Version         | From `package.json` → `v<major.minor>`     |

The Comptroller has its own SDK version. For example, `@sablier/evm-utils` 2.0.0 maps to `comptroller/v1.1`.

## SDK Path Structure

```
sdk/deployments/<protocol>/<version>/
├── broadcasts/
│   └── <chain_name>.json
├── README.md
└── (in src/evm/releases/<protocol>/<version>/)
    └── deployments.ts
```

## Step 1: Copy Broadcast File

```bash
cp broadcast/<SCRIPT_NAME>/<CHAIN_ID>/run-latest.json \
   <SDK_PATH>/deployments/<protocol>/<version>/broadcasts/<chain_name>.json
```

## Step 2: Update README.md

Edit `<SDK_PATH>/deployments/<protocol>/<version>/README.md`

### Deterministic Deployment

Add to `Mainnets` table (alphabetically):

```markdown
| <ChainName> | ChainID <ID>, Version <VERSION> |
```

### Non-deterministic Deployment

Add to `Exceptions` section:

```markdown
For <ChainName>, `CREATE` is used instead of `CREATE2`.
```

And to `Mainnets` table:

```markdown
| <ChainName> | No Salt |
```

Note: For Utils (Comptroller), the README.md follows a different structure. Always refer to the README.md in deployment
directory for the specific protocol.

## Step 3: Update deployments.ts

Edit `<SDK_PATH>/src/evm/releases/<protocol>/<version>/deployments.ts`

Note: For Utils (Comptroller), edit `<SDK_PATH>/src/evm/comptroller/deployments.ts`

### Utils Protocol (Comptroller)

```typescript
get(chains.<chainName>.id, {
  [manifest.SABLIER_COMPTROLLER]: [DEFAULT_ADDRESS, <BLOCK_NUMBER>],
}),
```

### Flow Protocol

Add alphabetically in `mainnets` array:

```typescript
get(chains.<chainName>.id, {
  [manifest.FLOW_NFT_DESCRIPTOR]: "<NFT_DESCRIPTOR_ADDRESS>",
  [manifest.SABLIER_FLOW]: ["<FLOW_ADDRESS>", <BLOCK_NUMBER>],
}),
```

### Lockup Protocol

```typescript
get(chains.<chainName>.id, {
  [manifest.LOCKUP_NFT_DESCRIPTOR]: "<NFT_DESCRIPTOR_ADDRESS>",
  [manifest.SABLIER_LOCKUP]: ["<LOCKUP_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_BATCH_LOCKUP]: "<BATCH_LOCKUP_ADDRESS>",
}),
```

### Airdrops Protocol

```typescript
get(chains.<chainName>.id, {
  [manifest.SABLIER_FACTORY_MERKLE_INSTANT]: ["<FACTORY_MERKLE_INSTANT_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_FACTORY_MERKLE_LL]: ["<FACTORY_MERKLE_LL_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_FACTORY_MERKLE_LT]: ["<FACTORY_MERKLE_LT_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_FACTORY_MERKLE_VCA]: ["<FACTORY_MERKLE_VCA_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_FACTORY_MERKLE_EXECUTE]: ["<FACTORY_MERKLE_EXECUTE_ADDRESS>", <BLOCK_NUMBER>],
}),
```

### Bob Protocol

```typescript
get(chains.<chainName>.id, {
  [manifest.SABLIER_BOB]: ["<BOB_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_ESCROW]: ["<ESCROW_ADDRESS>", <BLOCK_NUMBER>],
  [manifest.SABLIER_LIDO_ADAPTER]: ["<LIDO_ADAPTER_ADDRESS>", <BLOCK_NUMBER>], // Ethereum and Sepolia only
}),
```

## Extracting Values from Broadcast

| Field          | Location in broadcast JSON                                          |
| -------------- | ------------------------------------------------------------------- |
| Main Address   | `returns.<contractName>.value`                                      |
| NFT Descriptor | `returns.nftDescriptor.value` OR from `*NFTDescriptorAddresses.sol` |
| Block Number   | Receipt where `contractAddress` matches → `blockNumber` (hex)       |

### Convert block number

```bash
cast --to-dec 0xABB1A  # → 703258
```

## NFT Descriptor Handling

If NFT descriptor was **not deployed** (reused from existing):

- Get address from `scripts/solidity/*NFTDescriptorAddresses.sol`
- Still add to deployments.ts with the existing address
- Note in deployment summary that descriptor was reused

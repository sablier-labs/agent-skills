# Deployment Scripts

Patterns for Foundry deployment scripts (`*.s.sol`). Find examples in `scripts/solidity/`.

## Script Location

```
scripts/
└── solidity/
    ├── Deploy*.s.sol        # Contract deployments
    ├── Initialize*.s.sol    # Post-deployment setup
    └── Batch*.s.sol         # Multi-step operations
```

______________________________________________________________________

## Base Script Pattern

```solidity
// SPDX-License-Identifier: GPL-3.0-or-later
pragma solidity >=0.8.22;

import { BaseScript } from "./Base.s.sol";

contract DeployFoo is BaseScript {
    function run() public broadcast returns (address deployed) {
        deployed = address(new Foo(constructorArg));
    }
}
```

______________________________________________________________________

## BaseScript Inheritance

| Component            | Purpose                                 |
| -------------------- | --------------------------------------- |
| `broadcast` modifier | Wraps `vm.startBroadcast/stopBroadcast` |
| `broadcaster`        | Address derived from env vars           |

______________________________________________________________________

## Environment Variables

| Variable   | Purpose                         | Priority |
| ---------- | ------------------------------- | -------- |
| `ETH_FROM` | Explicit broadcaster            | 1st      |
| `MNEMONIC` | Derive from HD wallet (index 0) | 2nd      |

`BaseScript` falls back to a public test mnemonic when neither variable is set. It never reads `PRIVATE_KEY`. To sign
with a raw key, set `ETH_FROM` to its address and pass the key to Forge with `--private-key`.

______________________________________________________________________

## Script Patterns

### Simple Deployment

```solidity
function run() public broadcast returns (ISablierLockup lockup) {
    lockup = new SablierLockup(getComptroller(), nftDescriptor);
}
```

### Multi-Contract Deployment

```solidity
function run()
    public
    broadcast
    returns (
        ISablierLockup lockup,
        LockupNFTDescriptor nftDescriptor
    )
{
    nftDescriptor = new LockupNFTDescriptor();
    lockup = new SablierLockup(getComptroller(), address(nftDescriptor));
}
```

### Parameterized Script

```solidity
function run(address admin, address token) public broadcast returns (address) {
    return address(new Vault(admin, token));
}
```

______________________________________________________________________

## Running Scripts

### Simulation (dry run)

```bash
forge script scripts/solidity/Deploy.s.sol \
    --sig "run(address)" <ADMIN_ADDRESS> \
    --rpc-url $RPC_URL
```

### Broadcast (actual deployment)

```bash
forge script scripts/solidity/Deploy.s.sol \
    --sig "run(address)" <ADMIN_ADDRESS> \
    --rpc-url $RPC_URL \
    --broadcast \
    --verify
```

### With Specific Sender

```bash
ETH_FROM=0x... forge script scripts/solidity/Deploy.s.sol \
    --rpc-url $RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast
```

### Resume Failed Verification

```bash
forge script scripts/solidity/Deploy.s.sol --rpc-url $RPC_URL --resume --verify
```

______________________________________________________________________

## Verification

| Flag                  | Purpose                              |
| --------------------- | ------------------------------------ |
| `--verify`            | Verify on Etherscan after deploy     |
| `--etherscan-api-key` | API key (or set `ETHERSCAN_API_KEY`) |
| `--verifier-url`      | Custom verifier URL                  |

______________________________________________________________________

## Best Practices

| Practice                     | Reason                           |
| ---------------------------- | -------------------------------- |
| Always simulate first        | Catch errors before spending gas |
| Use `broadcast` modifier     | Consistent transaction handling  |
| Return deployed addresses    | Enable script composition        |
| Log constructor args         | Simplify verification            |
| Use deterministic deployment | Predictable addresses            |

______________________________________________________________________

## Deterministic Deployment

Deploy through CREATE2 with the `SALT` from `BaseScript`.

```solidity
function run() public broadcast returns (SablierLockup lockup) {
    lockup = new SablierLockup{ salt: SALT }(getComptroller(), nftDescriptor);
}
```

`SALT` encodes the chain ID and the package version, so addresses differ between chains. For the same address on every
chain, use a salt without the chain ID and identical constructor args. The NFT descriptor scripts do this with
`bytes32(abi.encodePacked(getVersion()))`.

______________________________________________________________________

## Post-Deployment Setup

```solidity
contract InitializeFoo is BaseScript {
    function run(address foo, address newAdmin) public broadcast {
        IFoo(foo).transferAdmin(newAdmin);
        IFoo(foo).setParameter(value);
    }
}
```

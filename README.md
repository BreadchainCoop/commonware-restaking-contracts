# commonware-restaking-contracts

Solidity contracts for building EigenLayer AVSs (Actively Validated Services) on the
[commonware-restaking](https://github.com/BreadchainCoop/commonware-restaking) stack.
The repo is a Foundry project that builds on
[eigenlayer-middleware](https://github.com/Layr-Labs/eigenlayer-middleware).

## Contracts

| Contract | Path | Purpose |
| --- | --- | --- |
| `AvsServiceManagerWrapper` | `src/AvsServiceManagerWrapper.sol` | Wraps a deployed EigenLayer `ServiceManager` and exposes the immutable `QUORUM_THRESHOLD`, `THRESHOLD_DENOMINATOR` and `BLOCK_STALE_MEASURE` values that AVS contracts read at runtime. |
| `Counter` | `src/examples/Counter.sol` | Example AVS contract: a counter that only increments when operators submit a valid aggregate BLS signature. |
| `BLSSigCheckOperatorStateRetriever` | `lib/eigenlayer-middleware` | Middleware helper that off-chain components use to fetch operator state for signature checks. Deployed by `script/DeployBLSSigCheck.s.sol`. |

### AvsServiceManagerWrapper

The constructor takes the underlying `ServiceManager` address, the quorum threshold as a
fraction (`QUORUM_THRESHOLD / THRESHOLD_DENOMINATOR`), and the maximum age in blocks of a
reference block. It rejects a zero address, a zero denominator, and a threshold greater
than 1.

Any other call is forwarded to the underlying `ServiceManager` with `staticcall`, so the
wrapper serves reads only. Calls that write state or need authorization must go
directly to the `ServiceManager` address.

### Counter (example)

`increment` can be called by anyone, but it reverts unless:

- `referenceBlockNumber` is in the past and no more than `BLOCK_STALE_MEASURE` blocks old;
- `msgHash` equals `sha256(abi.encode(number))`, the hash of the current value;
- the BLS signature checks out against the registry coordinator, and for every quorum the
  signing stake is at least `QUORUM_THRESHOLD / THRESHOLD_DENOMINATOR` of the total stake.

The threshold and staleness values come from the `AvsServiceManagerWrapper`, not
hard-coded constants. Use this contract as a template for your own AVS logic.

## Getting started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- An Ethereum JSON-RPC endpoint and a funded deployer key, for deployment

### Install and build

```shell
git clone --recurse-submodules https://github.com/BreadchainCoop/commonware-restaking-contracts.git
cd commonware-restaking-contracts
forge build
```

If you cloned without `--recurse-submodules`, run `git submodule update --init --recursive`
first.

### Test

```shell
forge test
```

### Format

```shell
forge fmt
```

## Deployment

### Environment setup

Copy the example environment file and fill in the values:

```shell
cp example.env .env
source .env
```

| Variable | Used by | Required | Description |
| --- | --- | --- | --- |
| `SERVICE_MANAGER_ADDRESS` | `DeployAvsServiceManagerWrapper` | yes | The deployed `ServiceManager` to wrap |
| `QUORUM_THRESHOLD` | `DeployAvsServiceManagerWrapper` | no (default `2`) | Quorum threshold numerator |
| `THRESHOLD_DENOMINATOR` | `DeployAvsServiceManagerWrapper` | no (default `3`) | Quorum threshold denominator |
| `BLOCK_STALE_MEASURE` | `DeployAvsServiceManagerWrapper` | no (default `300`) | Maximum reference-block age, in blocks |
| `REGISTRY_COORDINATOR_ADDRESS` | `DeployCounterScript` | yes | The AVS's `SlashingRegistryCoordinator` |
| `AVS_SERVICE_MANAGER_WRAPPER_ADDRESS` | `DeployCounterScript` | yes | The deployed `AvsServiceManagerWrapper` |

### Deploy

The `Counter` needs the wrapper's address, so deploy the wrapper first. `--broadcast`
sends the transactions; without it, forge only simulates the deployment.

1. **AvsServiceManagerWrapper**

   ```shell
   forge script script/DeployAvsServiceManagerWrapper.s.sol:DeployAvsServiceManagerWrapper \
     --rpc-url <your_rpc_url> --private-key <your_private_key> --broadcast
   ```

2. **Counter**: first set `AVS_SERVICE_MANAGER_WRAPPER_ADDRESS` to the address from step 1.

   ```shell
   forge script script/DeployCounter.s.sol:DeployCounterScript \
     --rpc-url <your_rpc_url> --private-key <your_private_key> --broadcast
   ```

3. **BLSSigCheckOperatorStateRetriever**: needs no configuration and can be deployed at
   any point.

   ```shell
   forge script script/DeployBLSSigCheck.s.sol:DeployBLSSigCheckScript \
     --rpc-url <your_rpc_url> --private-key <your_private_key> --broadcast
   ```

Each script writes the deployed address to
`script/deployments/<contract>/<chain_id>.json`.

## Related repositories

- [commonware-restaking](https://github.com/BreadchainCoop/commonware-restaking): Rust toolkit for building EigenLayer AVS applications
- [commonware-avs-node](https://github.com/BreadchainCoop/commonware-avs-node): Operator node software
- [commonware-avs-network-lookup](https://github.com/BreadchainCoop/commonware-avs-network-lookup): Operator registry reader

---

Maintained by [Breadchain Cooperative](https://github.com/BreadchainCoop).

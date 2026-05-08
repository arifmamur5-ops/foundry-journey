# Foundry Journey - Week 3 Mission

This repository contains my progress for Week 3 of the Web3 Infrastructure learning path, focusing on Ethereum development tools using Foundry.

### Hardware Specifications
* **Machine:** Lenovo V110
* **OS:** Arch Linux (Sway WM)
* **CPU:** AMD A9-9420 Radeon R5 dual-core
* **RAM:** 12GB
* **Storage:** 500GB Samsung 870 EVO SSD

## Tasks Accomplished
- [x] Initialized Foundry development environment.
- [x] Deployed `Counter.sol` smart contract to a local Anvil node.
- [x] Interacted with the contract using `cast send` to increment the state.
- [x] Verified the contract state using `cast call`.

## Technical Challenges
During the process, I encountered a port collision on `8545` caused by an active Docker daemon. I successfully resolved this by identifying the conflicting process and stopping the Docker containers to allow Anvil to bind to the port.

## Commands Used
### Deploy
```shell
forge create src/Counter.sol:Counter --rpc-url http://localhost:8545 --private-key <PRIVATE_KEY> --broadcast

```
### Interaction (Increment)
```shell
cast send <CONTRACT_ADDRESS> "increment()" --rpc-url http://localhost:8545 --private-key <PRIVATE_KEY>

```
### Verification
```shell
cast call <CONTRACT_ADDRESS> "number()(uint256)" --rpc-url http://localhost:8545

```
## Tools Version
 * forge v1.7.0
 * cast v1.7.0
 * anvil v1.7.0
```

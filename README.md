# Foundry Smart Contract Lottery (Raffle)

A provably random, automated lottery smart contract built with Solidity and Foundry. Users enter the raffle by paying an entrance fee in ETH, and a winner is automatically selected and paid out at fixed intervals using Chainlink VRF and Chainlink Automation.

> Built as part of the Cyfrin Updraft / Patrick Collins Foundry course, extended with additional unit tests and edge-case coverage.

## Architecture & Key Features

- **Core Contract (`src/Raffle.sol`):**
  - Implements a state machine (`OPEN` / `CALCULATING`) to prevent entries while randomness is being requested.
  - Uses **Chainlink VRF** for verifiable randomness (`rawFulfillRandomWords`) and **Chainlink Automation** (`checkUpkeep` / `performUpkeep`) for time-based, trustless execution.
  - Follows the **Checks-Effects-Interactions (CEI)** pattern and uses custom errors for gas-efficient reverts.
- **Deployment & Config (`script/`):**
  - `DeployRaffle.s.sol` & `HelperConfig.s.sol`: Network-aware deployment supporting local Anvil (with VRF mocks) and testnets (Sepolia).
  - `Interactions.s.sol`: Scripts to create subscriptions, fund them with LINK, and add consumers programmatically.
- **Testing (`test/unit/RaffleTest.t.sol`):**
  - Unit and fuzz tests covering entrance fees, state transitions, upkeep conditions, event emissions (`vm.recordLogs`), time manipulation (`vm.warp`, `vm.roll`), and failed ETH payout handling (`RejectEth` mock).

## Tech Stack

- **Solidity**
- **Foundry** (`Forge`, `Cast`, `Anvil`)
- **Chainlink VRF & Chainlink Automation**

## Getting Started

### Prerequisites

- Git
- Foundry (`forge`, `cast`, `anvil`)

### Installation


### Coverage

---------------------------+------------------+------------------+---------------+-----------------╮
| File                      | % Lines          | % Statements     | % Branches    | % Funcs         |
+===================================================================================================+   
|---------------------------+------------------+------------------+---------------+-----------------|
| src/Raffle.sol            | 100.00% (51/51)  | 100.00% (49/49)  | 100.00% (4/4) | 100.00% (10/10) |
|---------------------------+------------------+------------------+---------------+-----------------|

~~~bash
git clone https://github.com/Ox-wgX95/smart-contract-lottery.git
cd smart-contract-lottery
forge install
~~~

### Build

~~~bash
forge build
~~~

### Run Tests

~~~bash
forge test
~~~

Run with verbose trace output:

~~~bash
forge test -vvv
~~~

### Check Test Coverage

~~~bash
forge coverage
~~~


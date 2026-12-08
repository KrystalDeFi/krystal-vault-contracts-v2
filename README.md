# Krystal Vault Contracts

This repository contains the smart contracts for the Krystal Vault. The contracts are written in Solidity and are
designed to work with the Ethereum blockchain and other EVM-compatible chains. The contracts should work well with all
Uniswap V3 Liquidity Pool types.

## Table of Contents

- [Krystal Vault Contracts](#krystal-vault-contracts)
  - [Table of Contents](#table-of-contents)
  - [Installation](#installation)
  - [Usage](#usage)
    - [Compile](#compile)
    - [Test](#test)
    - [Deploy](#deploy)
  - [Deployment](#deployment)
  - [Workflow actions lockfile](#workflow-actions-lockfile)
  - [Contracts](#contracts)
  - [Events](#events)
  - [ConfigEncoderAndDecoder check](#configencoderanddecoder-check)
  - [High Level Design](#high-level-design)

## Installation

To install the dependencies, run:

```sh
yarn install
```

## Usage

### Compile

To compile the smart contracts, run:

```sh
yarn compile
```

### Test

To run the tests, use:

```sh
yarn test
```

### Deploy

To deploy the contracts, use:

```sh
yarn deploy -c base -n mainnet
```

## Deployment

The deployment scripts logic are located in the `scripts` directory. The main deployment logic script is
`deployLogic.ts`. The main deployment script is `cmd.sh`. The deployment script uses the `hardhat` framework to deploy
the contracts.

## Workflow actions lockfile

`.github/workflows/actions.lock` records the commit every action used by the workflows resolves to, and the runner
refuses any other commit. After adding or changing a `uses:` line, regenerate it with `gh actions-lock`, a GitHub CLI
extension (`gh extension install github/gh-actions-lock`), and commit the file with the workflow change. `gh
actions-lock --relock` moves a locked branch or tag, such as `pi-reviewer-action@main`, to the commit it points to now.

## Contracts

The main contracts in this repository are:

## Events

The contracts emit various events. Some of the key events are:

## ConfigEncoderAndDecoder check

```sh
forge test -vvv ./test/helpers/ConfigEncoder.sol
```

## High Level Design

![image](https://github.com/user-attachments/assets/0e919367-0789-4bd1-ba6e-dd3e28a61c55)

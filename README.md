# LedgerLogic

An Ethereum dApp for sending ETH with a message attached, with every transfer recorded on-chain.

Connect a MetaMask wallet, enter a recipient, amount and message, and the transfer is sent and logged by a Solidity smart contract. The front end reads the contract's full transaction history back from the chain and displays it.

## Features

- MetaMask wallet connection
- Send ETH with a message and keyword attached
- Every transfer is stored on-chain by the `Transactions` smart contract
- Transaction history read live from the blockchain

## Tech stack

| Part | Tools |
|---|---|
| Smart contract | Solidity, Hardhat |
| Front end | React (Vite), Tailwind CSS, ethers.js |
| Wallet | MetaMask |

## Project structure

```
smart_contract/   Solidity contract, Hardhat config, deploy scripts and tests
client/ledgerlogic/   React front end (wallet context, transfer form, history)
```

## Running locally

```bash
# 1. Deploy the contract
cd smart_contract
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network <your-network>

# 2. Start the front end (put the deployed contract address in src/utils/constants.js)
cd ../client/ledgerlogic
npm install
npm run dev
```

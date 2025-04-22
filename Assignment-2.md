In this assignment we'll go through some simple interactions with the Uniswap V3 smart contracts. It'll give you a basic understand of a DEX, Liquidity Pools and Automated Market Makers.

# Uniswap V3 Smart Contracts

Uniswap V3 smart contracts are divided into 2 repositories; [Core](https://github.com/Uniswap/v3-core) smart contracts and [Periphery](https://github.com/Uniswap/v3-periphery) smart contracts.

## Core

- `UniswapV3Factory`: provide the interface for pool creation and tracking.
- `UniswapV3Pool`: provide the core functionalities, like swap, mint, burn.

## Periphery

- `SwapRouter`: provide the interface for token trade.
- `NonfungiblePositionManager`: provide functionalities of adding/ removing/ modifying pool’s liquidity, and tokenize liquidity through NFT

In this assignment we are going to install the Uniswap V3 smart contracts locally. Once we have done this we will then:
1. Mint our MC token
2. Create a liquidity pool for our MC/WETH token
3. Mint or create liquidity for the liquidity pool
4. Do a swap using the liquidity in the liquidity pool

## Setup

To avoid the complexities in deploying the Uniswap V3 smart contracts locally, we will use a repository created specifically for that.

1. On your terminal, navigate to a directory/folder of your choice using `cd example/directory` and run the following git command in your terminal:
```bash
git clone https://github.com/FinHubSA/hardhat-uniswapV3-deploy.git
```

2. Navigate into the `hardhat-uniswapV3-deploy` then run the command `npm install` to install the nodejs libraries
```bash
cd hardhat-uniswapV3-deploy
npm install
```

> This command will:

> - Install the [uniswap V3 core and periphery](https://docs.uniswap.org/contracts/v3/overview) contract files.
> - Install the [uniswap V3 hardhat deploy scripts](https://github.com/Uniswap/hardhat-v3-deploy).


3. Now you will be able to deploy Uniswap V3 smart contracts on your local hardhat network which we will do in the assignment.

## Assignment

We'll use the `uniswap-pool` branch for Part 2 of the assignment.

1. First get the `uniswap-pool` branch and switch to it.
```bash
yarn test test/Assignment1.ts 
```

2. We'll fix the constructor method
- `TODO: create a _totalSupply of 1000 MC tokens with 18 decimal places for divisibility`
> NOTE: ETH also has 18 decimal places for divisibility. The smallest unit is called Wei. All values in smart contracts are measured in the smallest units. This is true for tokens as well.
- `TODO: create a vendor smart contract. This contract will be responsible for buying and selling your token in ETH`
> NOTE: Smart contracts can deploy other smart contracts. This is what Decentralized Exchanges do when creating liquidity pools for crypto currency pairs. Each pair has it's own smart contract that is deployed from the Factory smart contract of the DEX.
- `TODO: assign the vendorAddress using the newly created vendor smart contract`
- `TODO:  mint the _totalSupply of tokens to the vendor address`

2. We'll fix the Vendor smart contract
- `TODO: make the Vendor contract Ownable using Openzeppelin smart contracts`
- `TODO: edit the constructor to set the owner's address`

3. We'll fix the buyTokens method
- `TODO: make the buyTokens method a payable function`
- `TODO: check that the msg.value is set`
- `TODO: calculate the amount of tokens buyable`
> HINT: use the tokensPerEth. Tokens should be expressed in the lowest unit. Do some math to express in the simplest form. 
- `TODO: check that vendor has enough tokens to sell to msg.sender`
- `TODO: transfer the tokens from the vendor to the msg.sender`
- `TODO: calculate any change left from the MC token purchase and refund any excess`
- `TODO: emit a BuyTokens event`

4. We'll fix the sellTokens method
- `TODO: check that the requested tokens to sell > 0`
- `TODO: check that the user has enough tokens to do the swap`
- `TODO: check that the vendor has enough ETH to pay for the tokens`
- `TODO: transfer tokens to the vendor and check for success`
- `TODO: transfer ETH to the seller and check for success`

5. We'll fix the withdraw method
- `TODO: make sure only the owner can withdraw`
- `TODO: withdraw the total amount to the owner`

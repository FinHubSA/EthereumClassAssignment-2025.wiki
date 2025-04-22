In this assignment we'll go through some simple interactions with the Uniswap V3 smart contracts. It'll give you a basic understanding of a DEX, Liquidity Pools and Automated Market Makers. The 

# Uniswap V3 Smart Contracts

Uniswap V3 smart contracts are divided into 2 repositories; [Core](https://github.com/Uniswap/v3-core) smart contracts and [Periphery](https://github.com/Uniswap/v3-periphery) smart contracts.

## Core

- `UniswapV3Factory`: provide the interface for pool creation and tracking.
- `UniswapV3Pool`: provide the core functionalities, like swap, mint, burn.

## Periphery

- `SwapRouter`: provide the interface for token trade.
- `NonfungiblePositionManager`: provide functionalities of adding/ removing/ modifying pool’s liquidity, and tokenize liquidity through NFT

## Liquidity Locking

When a crypto asset project is created one of the ways to maximize the attractiveness of your project and ensure investor trust is by `locking liquidity`. Locking plays a huge component and is one of the most distinguishable signallers of project trustworthiness. Every project, especially presales, should be locking some of their liquidity.

[Liquidity locking](https://uncx.network/blog/liquidity-locking-explained#what-is-liquidity-locking) involves storing liquidity provider (LP) tokens in smart contracts for a pre-determined amount of time (locking/unlocking date). These smart contracts are called liquidity lockers. When developers add tokens to liquidity pools, they receive LP tokens representing the liquidity provided in the form of new tokens. Developers can at any time use the LP tokens to withdraw liquidity.

Liquidity lockers allow developers to preemptively lock away a set % of liquidity upon token launch for a specific period of time of their choosing. This prevents `instant rugging` upon launch (prevents them from being able to withdraw all project liquidity and disappear with it). It’s an approach that ensures developers don’t have control of users’ funds.

The point is simple — When an investor sees that a majority of the project’s liquidity is locked (whether presale stage or afterwards), they feel safer purchasing the token. This also encourages investors to purchase larger shares of the projects’ tokens.

### Liquidity Custodian

In this assignement we have a contract called LiquidityCustodian. This smart contract acts like a Liquidity Locker although we are not doing any locking for this assignment. The contract will simply hold the token that represents the Liquidity Providers' liquidity. It can be extended to be a liquidity locking smart contract. The LiquidityCustodian smart contract is going to have logic for:

1. Creating a liquidity pool for our MC/WETH token
2. Mint or create liquidity for the liquidity pool
3. Removing custody of the liquidity token and giving it back to the owner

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
> NOTE: We are using an earlier version of solidity and OpenZeppelin libraries. This is because we are using the @uniswap/v3-core and @uniswap/v3-periphery libraries (check packages/hardhat/package.json). These libraries require a lower version of OpenZeppelin and Solidity. We could have made our own interfaces for the Uniswap smart contracts we interact with and used latest versions of Solidity and OpenZeppelin.


1. First fetch the `uniswap-pool` branch from upstream and create a new local branch using the remote branch you fetched:
```bash
git fetch upstream uniswap-pool
git checkout -b uniswap-pool upstream/uniswap-pool
```

2. Run `yarn install` to make sure all dependencies are installed
```bash
yarn install
```

3. Run the tests. They should all fail.
```bash
yarn test test/Assignment2.ts 
```

4. We'll first fix the MemeCoin.sol smart contract
- `TODO: create a _totalSupply of 1000 tokens which have 18 decimal places`
> NOTE: ETH also has 18 decimal places for divisibility. The smallest unit is called Wei. All values in smart contracts are measured in the smallest units. This is true for tokens as well.
- `TODO: mint the _totalSupply of tokens to the owner`

5. We'll fix the LiquidityCustodian.sol smart contract
- `TODO: make the LiquidityCustodian contract an IERC721Receiver`
- `TODO: create the onERC721Received function`
> NOTE: the function should create an NFT deposit for the sender of NFT to this smart contract

6. We'll fix the _createDeposit method
- `TODO: get the details of the liquidity position from the uniswap NFT manager`
- `TODO: create Deposit object using the detail above and store it in the deposits mapping`
> NOTE: the owner of the deposit is whoever has created the liquidity position through this contract or elsewhere and sent this contract their NFT
- `TODO: store the tokenId in the owners' token array that is in the liquidityTokens mapping`

7. We'll fix the createPool method
- `TODO: assign WETH and MC addresses to new variables token0_ and token1_ addresses`
> NOTE: for a uniswap pool token0 address should be strictly less than token1 by sort order. 
- `TODO: create a liquidity pool of WETH and MC token using the uniswap factory`
- `TODO: assign the liquidityPoolAddress`
- `TODO: get the square of the price using at the _poolTick TickMath library from Uniswap`
> NOTE: sqrtPriceX96 is a A Fixed point number representing the square root of the ratio of the two assets (token1/token0)
- `TODO: initialize the liquidity pool with the sqrtPriceX96`
- `TODO: emit the PoolCreate event`

8. We'll fix the mintNewPosition method
- `TODO: transfer the token0, amount0ToMint, from the msg.sender to this contract`
- `TODO: transfer the token1, amount1ToMint, from the msg.sender to this contract`
- `TODO: approve the uniswap position manager to transfer amount0ToMint of token0`
- `TODO: approve the uniswap position manager to transfer amount1ToMint of token1`
- `TODO: mint the liquidity position in the uniswap position manager using the params above`
> NOTE: this returns the tokenId of the minted NFT that represents the liquidity position
- `TODO: create the deposit record for the minter/msg.sender`

9. We'll complete the _deleteLiquidityToken method
- `TODO: complete the functions _deleteLiquidityToken`
> NOTE: we implemented a similar method during tutorials

10. Run the tests. They should all pass.
```bash
yarn test test/Assignment2.ts 
```

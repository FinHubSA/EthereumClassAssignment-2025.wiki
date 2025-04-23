# Decentralized Exchanges

A decentralized exchange (DEX) like Uniswap is a platform that allows users to trade cryptocurrencies directly with each other, without relying on a centralized intermediary (like Binance or Coinbase). These transactions are facilitated by smart contracts which are self-executing programs when certain conditions are met. Here is an artilce on [cointelegraph](https://cointelegraph.com/learn/articles/what-are-decentralized-exchanges-and-how-do-dexs-work) to understand DEXs more. There are different models for a DEX as shown in the image below. Uniswap uses AMM (Automated Market Makers) mechanism for their DEX.

<div align="center">
<img width="763" alt="image" src="https://github.com/user-attachments/assets/9ba6760f-b119-4602-a98b-0244c4275b1e" />
</div>

## Automated Market Makers

Instead of matching buyers with sellers like a traditional exchange using order books, Uniswap uses liquidity pools (LPs) and a formula to determine prices. A LP is simply a smart contract that holds a pair of ERC-20 tokens (on Ethereum). These crypto currencies in the LP are supplied by liquidity providers who make their money from transaction fees when a trade happens in the LP smart contract.

The AMM must make sure that the prices of the 2 tokens in the LP relative to each other are reflective of the market demand and supply. If this is not the case arbitrageurs will take advantage of this such that the price is driven to the correct market price. For example, in a WETH/USDC liquidity pool, we want to make sure if there is more demand for WETH (which means users are draining WETH from the LP smart contract and living it with USDC) the price of WETH in terms of USDC should go up until equilibrium is reached.

To achieve this Uniswap uses a formula called the Constant Product Formula and AMM using it are called CPMM (Constant Product Market Makers):

<div align="center" style="font-size: large">
<h2>
𝑥 ⋅ 𝑦 = 𝑘
</h2>
</div>

Where: <br>
x is the amount of Token A in the pool <br>
y is the amount of Token B in the pool <br>
k is a constant (the product of the two) <br>

The resulting graph is shown below. This ensures that as one token is bought, its price increases, and the other decreases—automatically adjusting prices based on supply and demand. When a trade happens the quantities of x and y change but the equation should still hold. 

<div align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/7a64c281-7070-4ece-9623-cde97e42877f" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/bea00a9d-88e6-4673-9e50-bc15066992a7" />
</div>

<div align="center" style="font-size: large">
<h2>
( 𝑥 + Δ 𝑥 ) ⋅ ( 𝑦 - Δ 𝑦 ) = 𝑘
</h2>
</div>

### Slippage

The realized price after a trade is going to be `Δ 𝑥 / Δ 𝑦`. This price is going to be different from the price at which the LP was before the trade `𝑥 / 𝑦`. The difference is more pronounced for very large trades at low liquidity (i.e. when the amounts of the tokens are low). This is a cost to the trader and it is known as `slippage`.

### Impermanent Loss

Impermanent loss happens when token prices diverge from when you deposited liquidity. If one token’s price spikes or dumps, traders/arbitrageurs will rebalance the pool, leaving LPs with more of the underperforming token. The pool can end up drained of one token, especially in volatile pairs. A CPMM avoids drainage of one token for the other because the formula is `asymptotic`.

[Here](https://medium.com/@Knownsec_Blockchain_Lab/in-depth-analysis-of-the-slippage-and-impermanence-loss-of-the-amm-constant-product-model-fb0a86763a25) is a good breakdown of Slippage and Impermanent Loss costs.


## Uniswap V3

### [Concentrated Liquidity](https://blog.uniswap.org/uniswap-v3#concentrated-liquidity)

In Uniswap v2, liquidity is distributed evenly along an `𝑥 ⋅ 𝑦 = 𝑘` price curve, with assets reserved for all prices between 0 and infinity. For most pools, a majority of this liquidity is never put to use. As an example, the v2 DAI/USDC pair reserves just ~0.50% of capital for trading between $0.99 and $1.01 , the price range in which LPs would expect to see the most volume and consequently earn the most fees.

V2 LPs only earn fees on a small portion of their capital, which can fail to appropriately compensate for the price risk, `impermanent loss`, they take by holding large inventories in both tokens. Additionally, traders are often subject to high degrees of `slippage` as liquidity is spread thin across all price ranges.

In Uniswap v3, LP's can concentrate their capital within custom price ranges, providing greater amounts of liquidity at desired prices. In doing so, LPs construct individualized price curves that reflect their own preferences. Here is an article on [concentrated liquidity](https://www.rareskills.io/post/uniswap-v3-concentrated-liquidity).

### [Non Fungible Liquidity](https://blog.uniswap.org/uniswap-v3#nonfungible-liquidity)

As a byproduct of per-LP custom price curves, liquidity positions are no longer fungible and are not represented as ERC20 tokens in the core protocol.

Instead, LP positions will be represented by non-fungible tokens (NFTs). However, common shared positions can be made fungible (ERC20) via peripheral contracts or through other partner protocols. Additionally, trading fees are no longer automatically reinvested back into the pool on LPs' behalf.

Over time we expect increasingly sophisticated strategies to be tokenized, making it possible for LPs to participate while maintaining a passive user experience. This could include multi-positions, auto-rebalancing to concentrate around the market price, fee reinvestment, lending, and more.

## Liquidity Locking

When a crypto asset project is created one of the ways to maximize the attractiveness of your project and ensure investor trust is by `locking liquidity`. Locking plays a huge component and is one of the most distinguishable signallers of project trustworthiness. Every project, especially presales, should be locking some of their liquidity.

[Liquidity locking](https://uncx.network/blog/liquidity-locking-explained#what-is-liquidity-locking) involves storing liquidity provider (LP) tokens in smart contracts for a pre-determined amount of time (locking/unlocking date). These smart contracts are called liquidity lockers. When developers add tokens to liquidity pools, they receive LP tokens representing the liquidity provided in the form of new tokens. Developers can at any time use the LP tokens to withdraw liquidity.

Liquidity lockers allow developers to preemptively lock away a set % of liquidity upon token launch for a specific period of time of their choosing. This prevents `instant rugging` upon launch (prevents them from being able to withdraw all project liquidity and disappear with it). It’s an approach that ensures developers don’t have control of users’ funds.

The point is simple — When an investor sees that a majority of the project’s liquidity is locked (whether presale stage or afterwards), they feel safer purchasing the token. This also encourages investors to purchase larger shares of the projects’ tokens.

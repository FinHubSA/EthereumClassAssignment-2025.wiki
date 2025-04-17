During the tutorials we went through the [ERC-721](https://github.com/ethereum/ercs/blob/master/ERCS/erc-721.md) standard for Non Fungible Tokens. Any smart contract that implements this standard can mint (create) tokens that are unique. For this assignment we will look at the [ERC-20](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-20.md) standard. Any smart contract that implements this standard can mint tokens that are fungible meaning each token is identical in value and function to all others of the same type. 

# Fungibility

ERC-20 tokens are designed to be fungible, meaning one token is equivalent to another. The ERC-20 standard on the Ethereum blockchain is used by smart contracts to define the properties of the token, such as its name, symbol, and supply, as well as the rules for transferring tokens between accounts.

The ERC-20 standard promotes interoperability by providing a standardized API for tokens, making it easier to integrate them with other products and services, such as wallets and exchanges. ERC-20 smart contracts are used when creating tokens that will be used as Currency or Utility Tokens. 

For example, PicknPay could put their smart shopper points (SMP) program on the blockchain. This would mean shoppers with the SMP can trade them for other crypto currencies such as ETH (WETH if traded on a DEX like Uniswap). Depending on the demand for SMP, it's price relative to other crypto currencies might increase which could be an incentive for PicknPay to put their SMP on the blockchain as well.

# Key Points

These are the key functions to note for ERC-20 Tokens.

1. balanceOf(address account)
- Lets wallets show token balances of the address given in the parameter.

2. transfer(address to, uint256 amount)
- Enables sending tokens.

3. approve(address spender, uint256 amount)
- Allows third parties (like DEXs) to spend tokens. They still are owned by the owner until the third party transfers them elsewhere.
- This method has a similar function to the approval methods of the ERC-721 standard.
- To revoke an approval set the approval amount for an address to 0.

4. transferFrom(address from, address to, uint256 amount)
- Allows the actual transfer by a third party (e.g., after a trade on a DEX).

5. totalSupply()
- Tells apps how many tokens exist.

6. allowance(address owner, address spender)
- Shows how much a third party is allowed to spend.
- This shows the amount that the owner has approved the spender to spend.

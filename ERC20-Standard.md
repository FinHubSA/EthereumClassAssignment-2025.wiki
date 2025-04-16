During the tutorials we went through the [ERC-721](https://github.com/ethereum/ercs/blob/master/ERCS/erc-721.md) standard for Non Fungible Tokens. Any smart contract that implements this standard can mint (create) tokens that are unique. For this assignment we will look at the [ERC-20](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-20.md) standard. Any smart contract that implements this standard can mint tokens that are fungible meaning each token is identical in value and function to all others of the same type. 

# Fungibility

ERC-20 tokens are designed to be fungible, meaning one token is equivalent to another. The ERC-20 standard on the Ethereum blockchain is used by smart contracts to define the properties of the token, such as its name, symbol, and supply, as well as the rules for transferring tokens between accounts.

The ERC-20 standard promotes interoperability by providing a standardized API for tokens, making it easier to integrate them with other products and services, such as wallets and exchanges.

ERC-20 smart contracts are used when creating tokens that will be used as Currency or Utility Tokens.

# Key Points

These are the key functions to note for ERC-20 Tokens.

1. balanceOf(address account)
- Lets wallets show token balances of the address given in the parameter.

transfer(address to, uint256 amount) – enables sending tokens.

approve(address spender, uint256 amount) – allows third parties (like DEXs) to spend tokens.

transferFrom(address from, address to, uint256 amount) – allows the actual transfer by a third party (e.g., after a trade on a DEX).

totalSupply() – tells apps how many tokens exist.

allowance(address owner, address spender) – shows how much a third party is allowed to spend.

1. Per-token approval (approve)
- Grants a single address permission to transfer one specific NFT.
- Overwrites any previous approval for that token.
- Does not allow multiple approvals for the same NFT.

2. Operator approval (setApprovalForAll)
- Grants an address permission to transfer all of the owner's NFTs.
- Used by marketplaces and escrow services.
- Can be revoked anytime.
- It allows multiple operators to have the ability to transfer your tokens.

3. Approvals Can Be Overwritten
- Calling approve(newAddress, tokenId) overwrites any previous approval for that token.
- Only one address can be approved at a time per token.
- If approve(address(0), tokenId) is called, it revokes approval for that token.
- setApprovalForAll(operatorAddress, false) revokes approval for that operator.

4. Approved Addresses Can Transfer NFTs

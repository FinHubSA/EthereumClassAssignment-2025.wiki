In this prac we'll go through the basic concepts of the ERC-721 standard. We'll use the ERC-721 smart contract implementation by the OpenZeppelin library.

# Simple NFT

The smart contract we are testing, YourCollectible.sol is a simple smart contract that implements the [ERC-721](https://github.com/ethereum/ercs/blob/master/ERCS/erc-721.md) standard by extending the ERC721 abstract smart contract by OpenZeppelin. It also extends the ERC721Enumerable and ERC721URIStorage.

The enumeration extension is OPTIONAL for ERC-721 smart contracts. This allows your contract to publish its full list of NFTs and make them discoverable. If implemented, a program can find the total supply and get all the NFTs using a for loop. For each user, it's also possible to iterate the tokens they owner using tokenOfOwnerByIndex function which gives the `index`th nft owned by the address passed to the function.

The metadata/storage extension is OPTIONAL for ERC-721 smart contracts. This allows your smart contract to be interrogated for its name and for details about the assets which your NFTs represent. OpenSea the market place for NFTs says:

> Providing asset metadata allows applications like OpenSea to pull in rich data for digital assets and easily display them in-app. Digital assets on a given smart contract are typically represented solely by a unique identifier (e.g., the tokenId in ERC721), so metadata allows these assets to have additional properties, such as a name, description, and image.

The tokenURI function in your ERC721 or the uri function in your ERC1155 contract should return an HTTP or IPFS URL. When queried, this URL should return a JSON blob of data with the metadata for your token [Source: OpenSea](https://docs.opensea.io/docs/metadata-standards).

# Key Points

These are the key points to note for ERC-721 Token Approvals.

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

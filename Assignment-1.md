In this assignment we'll go through the basic concepts of the ERC-20 standard. We'll use the ERC-20 smart contract implementation by the OpenZeppelin library. The assignment is adapter from the [Speed Run Token Vendor](https://speedrunethereum.com/challenge/token-vendor) Challenge.

# Meme Coin ERC-20 Token

The smart contract we are going to test is the MemeCoin.sol. It is a simple smart contract that follows the ERC-20 standard for fungible tokens on Ethereum.

## Assignment

We'll use the main branch for Part 1 of the assignment.

1. Run the tests. They should fail.
```bash
yarn test test/Assignment1.ts 
```

2. We'll fix `addUser` method. The functionality is tested in the Mocha test case called `Add users`.
- `TODO: make sure the function can receive ether`
> hint: Only functions with `payable` in their signature can receive ether.
- `TODO: use require to check if the user sent ether in the calling transaction`
> hint: The msg.value global variable has the transaction value in wei
- `TODO: use require to check if user already exists or not`
> hint: Use the exists field in the User struct
- `TODO: use require to check if user length is less than MAX_PEOPLE`
> hint: Use solidity's string.concat and OpenZeppelin's Strings.toString method for the requirement error message

> Question: Why do we put the require methods at the top of the method?
- `TODO: create the user object in memory`
> hint: Use the User struct to check the fields to put
- `TODO: store the user in the users key value mapping and the userAddresses array`
- `TODO: emit the UserAdded log`

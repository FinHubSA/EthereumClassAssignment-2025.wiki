## Local Environment Set Up

The Set Up is part of the assignment. These are steps we already covered during the tuts. You will just be using a different Git Repository.

1. Navigate to a directory/folder of your choice using `cd example/directory` and run the following git command in your terminal:
```bash
git clone https://github.com/FinHubSA/EthereumClassAssignment-2025.git
```

> You’ll find two main packages in the packages directory:
> - hardhat: This package contains the Hardhat framework, which is used for compiling, testing, and deploying smart contracts.
> - nextjs: This package holds the code for the frontend application built with Next.js. It includes everything related to the user interface that interacts with your deployed smart contracts.

- These packages help separate the backend (smart contracts) and frontend (UI), streamlining the development process.

2. Run `yarn install` to install the nodejs libraries
```bash
yarn install
```

3. Open your VSCode and click on `file` then `open folder`. Find the folder you cloned your project into, click on it and then click `open` on the popup window.

<div style="flex-direction: row;">
<img src="https://github.com/user-attachments/assets/db3266f2-6c1a-4d55-8c3f-fa82f23d379d" width="400">
<img src="https://github.com/user-attachments/assets/0183d8a3-068a-4c1a-b73b-eecf02416ce4" width="400">
</div>

4. Open a terminal on you VSCode. Let’s start by running a local blockchain in a terminal with `yarn chain`.
```bash
yarn chain
```

5. Open a second terminal and run the command `yarn deploy`, which will compile and deploy the YourContract.sol smart contract, located in the `packages/hardhat/contracts` folder, in the local blockchain.
```bash
yarn deploy
```

6. In a third terminal, run `yarn start` to launch the frontend of your application.
```bash
yarn start
```

7. Open your browser and enter the url `http:localhost:3000`

This is the home page of Scaffold-ETH that we find at localhost:3000:

<img src="https://github.com/user-attachments/assets/f86e637b-725a-4334-ba65-e1f12532718a" width="700">

8. The submission for this assignment will be a github link to your own private repository.
- On your [github account](https://github.com/) create a new `private` repository called EthereumClassAssignment-2025. Please refer to [Step 2](https://github.com/FinHubSA/EthereumClassWorkshop-2025/wiki/Simple-Staking-Example#git-environment-set-up) of the tutorials guide.
> NOTE: Make your the assignment repository private
- Add me email as a collaborator on your private repository so that I can view and mark your assignment when you are done.
> Go to `settings` on your github account

> Select `collaborators`

> Select `add people` and add this email address to your repository `takunda.chirema@alumni.uct.ac.za`
- Set your origin url to be your newly created repository. Please refer to [Step 2](https://github.com/FinHubSA/EthereumClassWorkshop-2025/wiki/Simple-Staking-Example#git-environment-set-up) of the tutorials guide.
- Set your upstream url to be [FinHub's assignment repository](https://github.com/FinHubSA/EthereumClassAssignment-2025). Please refer to [Step 3](https://github.com/FinHubSA/EthereumClassWorkshop-2025/wiki/Simple-Staking-Example#git-environment-set-up) of the tutorials guide.



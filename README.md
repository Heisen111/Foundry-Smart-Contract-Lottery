
## Project Overview
The Smart Contract Lottery is a decentralized application that automates the process of running a fair and transparent lottery using smart contracts. Participants can enter the lottery by paying a predefined entry fee, and the contract autonomously selects a random winner after a set interval. The randomness and automation are ensured through on-chain verifiable randomness and automated execution, removing any manual interference or bias.

This project demonstrates the seamless coordination between smart contracts, randomness generation, and automation to create a fully trustless lottery system.

---

## Tech Stack
- **Solidity** – for writing and deploying the core lottery smart contract.  
- **Foundry** – used for testing, deployment, and managing the development workflow efficiently.  
- **Chainlink VRF & Automation** – ensures provably fair random winner selection and automated execution of the lottery cycle without manual triggers.


## Smart Contract Architecture
The **Raffle** contract is designed with modular clarity, adhering to Solidity’s best practices. It integrates randomness and automation through Chainlink VRF and Automation, ensuring a verifiable, hands-free lottery system.

### Key Components:
- **Enums:**  
  - `RaffleState` – Defines the current phase of the raffle (`OPEN` or `CALCULATING`).

- **State Variables:**  
  - `i_entranceFee` – Minimum ETH required to join the raffle.  
  - `i_interval` – Time interval between raffle rounds.  
  - `s_players` – Dynamic list storing all current participants.  
  - `s_recentWinner` – Tracks the most recent winner.  
  - `s_raffleState` – Indicates the raffle’s operational state.  
  - `i_keyHash`, `i_subscriptionId`, `i_callbackGasLimit` – Parameters for requesting randomness via Chainlink VRF.  
  - `s_lastTimeStamp` – Records the last time a raffle draw was completed.  

- **Events:**  
  - `RaffleEntered(address)` – Triggered when a participant joins.  
  - `RequestRaffleWinner(uint256)` – Emitted when a random winner request is made.  
  - `WinnerPicked(address)` – Announces the selected winner.  

- **Functions:**  
  - `enterRaffle()` – Allows users to participate by sending the entry fee.  
  - `checkUpKeep()` – Chainlink Automation checks this to see if a new draw should start.  
  - `performUpkeep()` – Requests randomness and transitions the raffle state.  
  - `fulfillRandomWords()` – Called by the VRF Coordinator to pick and reward the winner.  
  - Getter functions – Return contract data like entrance fee, players, state, and recent winner.  

---

## How It Works
1. **Entry Phase:**  
   Users call `enterRaffle()` and pay the entry fee. The player’s address is added to the participant list.

2. **Automation Check:**  
   The `checkUpKeep()` function ensures certain conditions are met:
   - Enough time has passed since the last draw.  
   - The raffle is open.  
   - There are participants and ETH in the contract.

3. **Triggering Randomness:**  
   When all conditions are true, `performUpkeep()` is executed automatically.  
   It requests a random number from Chainlink VRF, closing new entries temporarily.

4. **Winner Selection:**  
   Once the random number is received, `fulfillRandomWords()` determines a winner using modular arithmetic and sends the entire balance to the winner’s address.

5. **Reset Cycle:**  
   After payout, the contract resets — clearing the player list, updating the timestamp, and reopening the raffle for the next round.

This flow ensures complete transparency, verifiable randomness, and an automated cycle — no manual intervention, no bias, just trustless fun.

## Deployment & Testing

### Deployment
This project uses a **Makefile** to simplify deployment steps for different environments.

Before deploying, make sure you have your `.env` file set up with:
- `SEPOLIA_RPC_URL`
- `PRIVATE_KEY`
- `ETHERSCAN_API_KEY`

**To deploy locally (Anvil):**
```bash
make anvil
make deploy
```
**To deploy on Sepolia testnet:**
```bash
make deploy ARGS="--network sepolia"
```
**Additional Commands:**
```
make createSubscription     # Creates a new Chainlink VRF subscription
make addConsumer            # Adds the deployed contract as a VRF consumer
make fundSubscription       # Funds the VRF subscription
```

### Testing
The project uses Foundry for testing smart contract logic efficiently.

To run all tests:

```
make test
```

```
forge test -vvvv
```

## Conclusion
The Smart Contract Lottery brings together automation, verifiable randomness, and decentralized logic to create a fair, transparent, and trustless raffle system.  
By leveraging on-chain randomness and time-based automation, it eliminates manual interference while maintaining complete transparency on the blockchain.

This project serves as a practical example of how smart contracts can replicate and enhance traditional systems through autonomy and cryptographic trust.  
It’s a step toward a world where fairness is written in code — and everyone plays by the same rules.

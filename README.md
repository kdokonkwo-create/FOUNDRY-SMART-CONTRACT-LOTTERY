# 🎲 Decentralized Lottery (Raffle)

A decentralized lottery protocol built with **Solidity**, **Foundry**, **Chainlink VRF v2.5**, and **Chainlink Automation**.

The protocol allows users to enter a raffle by paying an entrance fee. At predefined intervals, Chainlink Automation automatically triggers winner selection, while Chainlink VRF provides verifiable randomness to ensure a fair and tamper-proof outcome.

---

# 📌 Live Deployment

### Network

* Sepolia Testnet

### Contract Address

```text
0x0A2BFe44e29FAC242Be4722f6eDC70477ec689A0
```

### Verified Contract

```text
https://sepolia.etherscan.io/address/0x0A2BFe44e29FAC242Be4722f6eDC70477ec689A0
```



---

# 🚀 Features

* Fully decentralized raffle system
* Trustless winner selection
* Chainlink VRF v2.5 integration
* Chainlink Automation integration
* Automated winner selection
* Automatic prize payout
* Secure state management
* Unit, Mock-Based, and Staging Test Suites
* Sepolia testnet deployment support

---

# 🏗️ System Architecture

```text
                   ┌─────────────────────┐
                   │     Participants    │
                   └──────────┬──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │      Raffle      │
                    │    Contract      │
                    └────────┬─────────┘
                             │
                             ▼
                 ┌──────────────────────┐
                 │ Chainlink Automation │
                 └──────────┬───────────┘
                            │
                            ▼
                ┌────────────────────────┐
                │ performUpkeep() Called │
                └──────────┬─────────────┘
                           │
                           ▼
                ┌────────────────────────┐
                │ Request Random Number  │
                └──────────┬─────────────┘
                           │
                           ▼
                 ┌─────────────────────┐
                 │ Chainlink VRF v2.5  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Select Winner       │
                 │ Send Prize Pool     │
                 │ Reset Raffle        │
                 └─────────────────────┘
```

---

# ⚙️ How It Works

## 1. Enter the Raffle

Users join the raffle by calling:

```solidity
enterRaffle()
```

and paying the required entrance fee.

---

## 2. Automation Monitoring

Chainlink Automation continuously checks:

* Has enough time passed?
* Is the raffle currently open?
* Are there active participants?
* Does the contract contain ETH?

These checks are performed through:

```solidity
checkUpkeep()
```

---

## 3. Randomness Request

When upkeep conditions are satisfied:

```solidity
performUpkeep()
```

requests a random number from Chainlink VRF.

---

## 4. Winner Selection

Chainlink VRF responds through:

```solidity
fulfillRandomWords()
```

The contract then:

* Selects a winner
* Transfers the prize pool
* Resets the raffle
* Opens a new raffle round

---

# 📂 Project Structure

```text
foundry-smart-contract-lottery/
│
├── src/
│   └── Raffle.sol
│
├── script/
│   ├── DeployRaffle.s.sol
│   ├── HelperConfig.s.sol
│   └── Interactions.s.sol
│
├── test/
│   ├── mocks/
│   │   └── LinkToken.sol
│   │
│   ├── staging/
│   │   └── RaffleStagingTest.t.sol
│   │
│   └── unit/
│       └── RaffleTest.t.sol
│
├── lib/
│   ├── forge-std/
│   ├── foundry-devops/
│   ├── chainlink-brownie-contracts/
│   └── solmate/
│
├── foundry.toml
├
└── README.md
```

---

# 🔑 Core Functions

## enterRaffle()

Allows users to enter the raffle by paying the required entrance fee.

---

## checkUpkeep()

Determines whether upkeep conditions have been met.

Returns:

* upkeepNeeded

---

## performUpkeep()

Requests randomness from Chainlink VRF when upkeep conditions are satisfied.

---

## fulfillRandomWords()

Receives the random number from Chainlink VRF and:

* Selects a winner
* Transfers winnings
* Resets the raffle
* Reopens the raffle

---




# 🚀 Deployment

Deploy to Sepolia:

```bash
forge script script/DeployRaffle.s.sol \
--rpc-url $SEPOLIA_RPC_URL \
--private-key $PRIVATE_KEY \
--broadcast \
--verify
```

---

# 🔗 Chainlink Services Used

## Chainlink VRF v2.5

Used to:

* Generate verifiable randomness
* Ensure fair winner selection
* Prevent manipulation of lottery outcomes

---

## Chainlink Automation

Used to:

* Monitor raffle conditions
* Trigger upkeep automatically
* Eliminate manual winner selection

---

# 🛠️ Built With

* Solidity
* Foundry
* Chainlink VRF v2.5
* Chainlink Automation
* Solmate
* Forge Standard Library (forge-std)
* Foundry DevOps Tools
* Sepolia Testnet

---

# 🔒 Security Considerations

## Verifiable Randomness

Winner selection relies on Chainlink VRF, preventing manipulation by:

* Users
* Contract deployers
* Validators

---

## State Protection

The raffle enters a calculating state before requesting randomness, preventing new entries during winner selection.

---

## Automated Execution

Chainlink Automation ensures upkeep execution only occurs when predefined conditions are met.

---

# 📈 Future Improvements

* Multiple concurrent raffles
* Dynamic entrance fees
* NFT ticket integration
* Frontend application
* Historical raffle analytics
* Multi-winner support
* Cross-chain deployment

---

# 👨‍💻 Author

**OKONKWO KAOSIDE DAVID**

Built as part of my smart contract development journey through the Cyfrin Foundry curriculum, with independent deployment, testing, debugging, and Chainlink integration.

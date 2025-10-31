# Decentralized Voting System

## Project Description

The Decentralized Voting System is a blockchain-based voting application built on Ethereum using Solidity smart contracts. This system ensures transparent, tamper-proof, and verifiable elections where each registered address can cast exactly one vote. The contract eliminates the need for a central authority to count votes, as all voting data is stored immutably on the blockchain and can be verified by anyone.

## Project Vision

Our vision is to revolutionize democratic processes by leveraging blockchain technology to create a voting system that is:
- **Transparent**: All votes are recorded on the blockchain and publicly verifiable
- **Secure**: Cryptographic principles ensure vote integrity and prevent tampering
- **Accessible**: Anyone with an Ethereum address can participate in elections
- **Trustless**: No central authority is needed to manage or count votes
- **Immutable**: Once cast, votes cannot be changed or deleted

We aim to provide a foundation for fair and transparent elections that can be used by organizations, DAOs, communities, and eventually, governmental bodies.

## Key Features

- **One Person, One Vote**: Each Ethereum address can vote only once per election
- **Admin Controls**: Election administrator can add candidates and control voting periods
- **Real-time Results**: Vote counts are publicly accessible and updated instantly
- **Candidate Management**: Easy addition of candidates to the ballot
- **Voting Period Control**: Admin can start and stop voting as needed
- **Event Logging**: All major actions emit events for transparency and tracking
- **Voter Verification**: Anyone can check if an address has already voted
- **Immutable Records**: All votes are permanently recorded on the blockchain

## Future Scope

- **Multi-Election Support**: Allow multiple simultaneous elections with different candidate sets
- **Voter Registration System**: Implement a whitelist mechanism for controlled voter access
- **Delegate Voting**: Enable users to delegate their voting power to trusted representatives
- **Time-bound Elections**: Automatic start and end times for voting periods
- **Weighted Voting**: Support for governance tokens where voting power is proportional to token holdings
- **Anonymous Voting**: Implement zero-knowledge proofs to ensure voter privacy while maintaining transparency
- **Results Analytics**: Built-in functions to calculate winner, voter turnout, and statistical data
- **Mobile DApp**: Create a user-friendly mobile interface for easier voting access
- **Integration with ENS**: Allow voting using Ethereum Name Service domains instead of addresses
- **Quadratic Voting**: Implement quadratic voting mechanisms for more nuanced preference expression

---

### Project Structure
```
DecentralizedVotingSystem/
├── Project.sol
└── README.md
```

### Getting Started

1. Deploy the `Project.sol` contract to an Ethereum network (testnet recommended for testing)
2. The deployer address automatically becomes the admin
3. Admin adds candidates using `addCandidate()`
4. Admin activates voting using `toggleVoting()`
5. Voters cast their votes using `vote()`
6. Anyone can check results using `getResults()`

### Technologies Used
- Solidity ^0.8.0
- Ethereum Blockchain
- Smart Contracts

- ##Contract Details : 0x29ee8f23bc576bb3325b6a52e68dd6900eda9808
- <img width="1470" height="732" alt="image" src="https://github.com/user-attachments/assets/6b10cd74-535c-46df-a875-bfe661d07c20" />


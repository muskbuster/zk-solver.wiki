# Tachyon Technical Wiki

> **Tachyon** is a low-latency, ZK-powered solver network for the Open Intents Framework that uses Zero-Knowledge proofs for instant, cryptographically-verified intent settlement.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Components](#components)
- [Protocol Flow](#protocol-flow)
- [ZK Implementation](#zk-implementation)
- [Smart Contracts](#smart-contracts)
- [Security Model](#security-model)
- [FAQ](#faq)

---

## Overview

### What is Tachyon?

Tachyon is a solver network that eliminates traditional consensus bottlenecks in cross-chain intent fulfillment by using Zero-Knowledge proofs for verification. Instead of waiting for optimistic challenge periods, solvers can prove their fulfillment cryptographically and receive instant rewards.

### Key Benefits

| Traditional Systems | Tachyon |
|-------------------|---------|
| 60+ minute settlement delays | Instant settlement |
| Consensus-based verification | Cryptographic proof verification |
| O(N) gas costs | O(1) verification costs |
| Delayed solver rewards | Immediate compensation |

### Supported Networks

- Ethereum Mainnet
- Polygon
- Arbitrum
- Optimism
- Base
- *Additional networks via light client integration*

---

## Architecture

### System Overview

Tachyon implements a three-layer architecture inspired by the Across Protocol:

```mermaid
graph TB
    A[Intent Request Layer] --> B[Solver Network Layer]
    B --> C[ZK Settlement Layer]
    
    A1[User Intent] --> A2[RFQ System]
    B1[Solver Competition] --> B2[Intent Fulfillment]
    C1[ZK Proof Generation] --> C2[Instant Verification]
```

### Core Design Principles

1. **Cryptographic Verification Over Consensus** – Use ZK proofs instead of social consensus.
2. **Instant Settlement** – Eliminate optimistic delays through mathematical proofs.
3. **Cross-Chain Light Clients** – Maintain verified state across all supported chains.
4. **Solver Incentive Alignment** – Immediate rewards encourage liquidity provision.

---

## Components

### Intent Request Layer

The entry point for users to submit cross-chain intents.

#### Intent Structure

```solidity
struct Intent {
    address user;           // Intent originator
    uint256 sourceChain;    // Source chain ID
    uint256 destChain;      // Destination chain ID
    address tokenIn;        // Input token address
    address tokenOut;       // Output token address
    uint256 amountIn;       // Input amount
    uint256 minAmountOut;   // Minimum output amount
    address recipient;      // Funds recipient
    uint256 deadline;       // Intent expiration
    bytes32 intentHash;     // Unique intent identifier
    bytes signature;        // User signature
}
```

#### RFQ (Request for Quote) System

1. **Quote Request**: User broadcasts intent to the solver network.
2. **Quote Collection**: Solvers respond with competitive quotes.
3. **Quote Selection**: User selects the optimal quote and signs.
4. **Intent Broadcast**: Signed intent is distributed to the network.

### Solver Network Layer

A competitive network of solvers that fulfill user intents.

#### Solver Requirements

- **Liquidity**: Pre-funded assets across supported chains.
- **Infrastructure**: ZK proving capabilities (NOIR/RISC Zero).
- **Monitoring**: Real-time intent feed processing.
- **Security**: Stake deposited for network participation.

#### Solver Operations

1. **Intent Monitoring**: Subscribe to intent feeds across chains.
2. **Quote Generation**: Calculate optimal pricing and submit quotes.
3. **Intent Claiming**: Claim exclusive fulfillment rights.
4. **Fulfillment Execution**: Transfer assets to the recipient.
5. **Proof Generation**: Create a ZK proof of correct fulfillment.
6. **Settlement Submission**: Submit proof for verification and reward.

### ZK Settlement Layer

A cryptographic verification system that replaces traditional consensus.

#### Verified Properties

The ZK circuit proves three essential properties:

| Property | Description | Verification Method |
|----------|-------------|-------------------|
| **Correct Recipient** | Funds sent to the intended recipient | Address matching + transaction inclusion |
| **Optimal Pricing** | Best available price achieved | Price comparison + market data |
| **Authorized Solver** | Legitimate solver fulfilled intent | Solver registry + authorization proof |

#### Settlement Architecture

```
ZK Proof → ZK Verify Platform → On-Chain Verification → Instant Reward
```

---

## Protocol Flow

### 1. Intent Submission

```typescript
// User submits intent
const intent = await tachyon.submitIntent({
  sourceChain: 1,     // Ethereum
  destChain: 137,     // Polygon
  tokenIn: USDC_ETH,
  tokenOut: USDC_POLY,
  amountIn: ethers.utils.parseUnits("1000", 6),
  minAmountOut: ethers.utils.parseUnits("999", 6),
  recipient: "0x...",
  deadline: Date.now() + 3600000 // 1 hour
});
```

### 2. Solver Competition

```typescript
// Solvers provide quotes
const quotes = await Promise.all([
  solver1.getQuote(intent),
  solver2.getQuote(intent),
  solver3.getQuote(intent)
]);

// User selects best quote
const bestQuote = selectOptimalQuote(quotes);
const signedIntent = await user.signIntent(intent, bestQuote);
```

### 3. Intent Fulfillment

```typescript
// Winning solver fulfills intent
const fillReceipt = await solver.fulfillIntent(signedIntent);

// Generate ZK proof of fulfillment
const proof = await solver.generateProof({
  intent: signedIntent,
  fillReceipt: fillReceipt,
  blockProof: await getBlockInclusionProof(fillReceipt.txHash),
  solverProof: await getSolverAuthProof(solver.address)
});
```

### 4. ZK Verification & Settlement

```typescript
// @todo
```

---

## ZK Implementation

### Circuit Architecture

Tachyon uses modular ZK circuits.  
@todo

#### Core Circuits

1. **Block Inclusion Circuit**
2. **State Transition Circuit**
3. **Pricing Verification Circuit**

### Proof Generation
@todo

```typescript
// @todo
```

### ZK Verify Integration
@todo

```solidity
// @todo
```

---

## Smart Contracts

### Hub Chain Contracts

#### TachyonHub.sol
*Main settlement and coordination contract*

```solidity
contract TachyonHub {
    mapping(bytes32 => Settlement) public settlements;
    bytes32 public merkleRoot;
    
    function submitProof(
        bytes calldata zkProof,
        uint256[] calldata publicInputs
    ) external;
    
    function updateMerkleRoot(bytes32 newRoot) internal;
    function rewardSolver(address solver, uint256 amount) internal;
}
```

#### SolverRegistry.sol
*Solver management and staking*

```solidity
contract SolverRegistry {
    struct Solver {
        uint256 stake;
        uint256 reputation;
        bool active;
        uint256[] supportedChains;
    }
    
    mapping(address => Solver) public solvers;
    
    function registerSolver(uint256[] calldata chains) external payable;
    function slashSolver(address solver, uint256 amount) external;
}
```

### Spoke Chain Contracts

#### TachyonSpoke.sol
*Chain-specific intent handling*

```solidity
contract TachyonSpoke {
    mapping(bytes32 => Intent) public intents;
    ILightClient public lightClient;
    
    function submitIntent(Intent calldata intent) external;
    function fulfillIntent(bytes32 intentHash) external;
    function verifyFulfillment(bytes32 intentHash) external view returns (bool);
}
```

#### LightClient.sol
*Cross-chain state verification*

```solidity
contract LightClient {
    mapping(uint256 => bytes32) public verifiedBlockHashes;
    mapping(uint256 => uint256) public blockNumbers;
    
    function updateBlockHash(
        uint256 chainId,
        uint256 blockNumber,
        bytes32 blockHash,
        bytes calldata proof
    ) external;
    
    function verifyBlockHash(
        uint256 chainId,
        bytes32 blockHash
    ) external view returns (bool);
}
```

---

## Security Model

### Threat Vectors & Mitigations

| Threat | Impact | Mitigation |
|--------|--------|-----------|
| Malicious Solver | Fund theft | Staking + slashing mechanism |
| Invalid Proofs | Settlement errors | ZK verification + circuit audits |
| Light Client Attacks | Cross-chain inconsistency | Multi-source verification |
| MEV Attacks | Price manipulation | Encrypted mempools + commit-reveal |

### Economic Security

#### Staking Requirements
- **Minimum Stake**: Tokens that the solver is willing to provide liquidity for.
- **Slashing Conditions**: Invalid proofs, failed fulfillments.
- **Reputation System**: Historical performance tracking.

#### Reward Structure
```
Solver Reward = Base Fee + Performance Bonus + Speed Bonus
```

## FAQ

### General Questions

**Q: How does Tachyon differ from Across Protocol?**  
A: Tachyon replaces Across's optimistic verification with ZK proofs, enabling instant settlement instead of 60+ minute delays.

**Q: What chains does Tachyon support?**  
A: Currently Ethereum, Polygon, Arbitrum, Optimism, and Base. Additional chains can be added via light client integration.

**Q: How fast are settlements?**  
A: Settlements are instant once ZK proofs are verified on-chain (typically 1–2 blocks).

### Technical Questions

**Q: What ZK proving systems are supported?**  
A: NOIR and RISC Zero are supported through the ZK Verify platform integration.

**Q: How are cross-chain state proofs verified?**  
A: Each chain maintains light clients that track verified block hashes from other chains, ensuring settlement authenticity.

**Q: What happens if a solver submits an invalid proof?**  
A: Invalid proofs are rejected by the ZK verifier, and the solver's stake may be slashed for repeated failures.

### Economic Questions

**Q: How are solver rewards calculated?**  
A: Rewards include base fees, performance bonuses, and speed incentives based on fulfillment quality.

**Q: What are the gas costs?**  
A: O(1) verification costs regardless of transaction volume, significantly lower than traditional systems.

---

*Last updated: June 2025*
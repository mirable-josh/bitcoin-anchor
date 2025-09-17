# BitcoinAnchor Protocol

## Overview

The **BitcoinAnchor Protocol** is a next-generation Bitcoin-native **liquid stacking** system that optimizes yield by leveraging **Stacks Layer 2**. It combines the security of Bitcoin’s proof-of-work consensus with decentralized finance (DeFi) composability, enabling users to stake STX with enhanced reward structures, governance participation, and institutional-grade risk management.

BitcoinAnchor is designed to maximize Bitcoin yield while maintaining strict adherence to decentralization principles. Through a combination of **tiered rewards**, **governance mechanisms**, and **staking lock multipliers**, the protocol provides sustainable incentives for both retail and institutional participants.

---

## System Architecture

The protocol is composed of the following high-level components:

* **STX Pooling Layer**
  Aggregates user deposits into a global staking pool, enabling collective participation in Stacks PoX (Proof of Transfer).

* **User Position Management**
  Tracks individual user staking positions, collateral balances, voting power, and reward multipliers.

* **Tiered Rewards Engine**
  Implements a tier system based on stake size and lock period, granting higher multipliers and unlocking advanced features for larger commitments.

* **Governance Framework**
  Allows token holders with sufficient voting power to propose, vote, and execute governance actions through on-chain proposals.

* **Contract Control & Safety Mechanisms**
  Includes contract pause/resume capabilities and cooldown mechanics for secure unstacking.

---

## Contract Architecture

### Core Contract Components

1. **Token Definition**

   * `BITCOIN-ANCHOR-TOKEN` – Fungible token representing the liquid staking derivative.

2. **Constants & Errors**

   * Predefined constants for authorization, validation, and error codes.
   * Error codes (`ERR-*`) ensure strict contract safety and predictable error handling.

3. **State Variables**

   * Global state flags (`contract-paused`, `emergency-mode`).
   * Pool-level data (`stx-pool`).
   * Reward parameters (base rate, bonus rate, cooldown, minimum stake).

4. **Data Maps**

   * `UserPositions` → Tracks per-user collateral, staking amounts, voting power, and tier level.
   * `StackingPositions` → Tracks active stake, lock period, cooldown, and rewards.
   * `TierLevels` → Configures staking tiers with minimum stake requirements, multipliers, and feature flags.
   * `Proposals` → Stores governance proposals, votes, and execution state.

---

### Key Functions

#### **Staking Operations**

* `stake-stx(amount, lock-period)` → Stake STX into the protocol with an optional lock to boost rewards.
* `initiate-unstake(amount)` → Begin cooldown for unstaking.
* `complete-unstake()` → Withdraw STX after cooldown.

#### **Governance**

* `create-proposal(description, voting-period)` → Create governance proposals.
* `vote-on-proposal(proposal-id, vote-for)` → Vote for or against proposals based on voting power.

#### **Contract Control**

* `pause-contract()` / `resume-contract()` → Administrative contract pause/resume.

#### **Read-Only Queries**

* `get-contract-owner()` → Returns contract owner.
* `get-stx-pool()` → Returns current STX pool balance.
* `get-proposal-count()` → Returns total proposals created.

---

## Data Flow (Simplified)

1. **Staking**

   * User stakes STX → Contract validates → Transfers STX into pool → Updates user + pool state.

2. **Reward Accumulation**

   * Rewards are calculated based on:
     `stake-amount × base-rate × tier-multiplier × lock-multiplier × elapsed-blocks`

3. **Unstaking**

   * User initiates unstake → Cooldown starts.
   * After cooldown → STX transferred back to user → Position cleared.

4. **Governance Lifecycle**

   * Proposal created by eligible user.
   * Community votes during active window.
   * Votes tallied → If quorum/met → Proposal can be executed.

---

## Security & Risk Management

* **Minimum Stake** prevents spam staking.
* **Cooldown Periods** mitigate sudden liquidity drains.
* **Tier System** incentivizes longer-term staking commitments.
* **Pause/Resume Controls** allow emergency interventions.
* **Error Handling** ensures predictable contract behavior.

---

## Getting Started

### Deployment

1. Deploy the contract with `initialize-contract`.
2. Configure tier levels and parameters.
3. Begin staking operations.

### Usage Example

```clarity
;; Stake 2M STX with a 1-month lock
(contract-call? .bitcoin-anchor-protocol stake-stx u2000000 u4320)

;; Create a governance proposal with 500 block voting period
(contract-call? .bitcoin-anchor-protocol create-proposal "Increase reward rate" u500)

;; Vote for a proposal
(contract-call? .bitcoin-anchor-protocol vote-on-proposal u1 true)
```

---

## Future Extensions

* Integration with cross-chain bridges for **BTC-native yield farming**.
* Advanced **analytics dashboards** for real-time staking metrics.
* Expanded **tier features** (insurance pools, boosted governance rights).

---

## License

This protocol is released under the **MIT License**.

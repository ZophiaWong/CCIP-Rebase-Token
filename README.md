# Cross-chain Rebase Token

## Core Rebase Token Design Principles

1. Protocol Deposit Mechanism:
   - Requirement: "A protocol that
     - allows user to deposit into a vault
     - and in return, receive rebase tokens that represent their underlying balance."
   - Implementation:
     - Users will interact with a `Vault` smart contract to deposit a base assert(e.g., ETH or ERC20 stablecoin).
     - In exchange for their deposit, the Vault will facilitate the minting of an equivalent amount of our `Rebase Token` to the user.
     - These tokens signify the user's proportional claim on the asserts held within the Vault, including any interest earned over time.
2. Rebase Token Dynamic Balances:
   - Requirement:
     - "Rebase token -> `balanceof` function is dynamic to show the changing balance with time."
   - Clarification:
     - A user's token balance should appear to increase linearly based on the applicable interest rate.
   - Interest Realization Mechanism:
   - Solution:

### Understanding the Interest Rate Mechanism

- a

### Important Consideration

- a

## Key Takeaways and Learning Objectives

By working through this project, you will gain practical experience and understanding in:

- Implementing Chainlink CCIP for cross-chain token transfer.
- Adapting existing or custom tokens (like our rebase token) for use with CCIP.
- Designing and coding a rebase token with time-based interest accrual.
- Utilizing advanced Solidity features like the `super` keyword in inheritance hierarchies.
- Mastering advanced Foundry testing techniques:
  - Fuzz testing stateful contracts with time-dependent logic.
  - Addressing precision issues in tests using approximate assertions.
  - Setting up and executing fork tests for cross-chain scenarios.
  - Employing local simulation tools like Chainlink Local for CCIP testing.
- Applying cross-chain design patterns like burn-and-mint bridging.
- Automating deployment and interaction workflows using bash and Foundry scripting.

Remember, the dynamic nature of rebase token balances and the complexities of cross-chain interactions necessitate rigorous testing. Fork testing and tools that simulate the cross-chain environment locally are invaluable for ensuring the correctness and the security of such systems.

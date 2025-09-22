# BTCPrivacyPool

BTCPrivacyPool is a cross-chain AMM liquidity pool with privacy features for Bitcoin transactions built on the Stacks blockchain using Clarity smart contracts.

## Description

This project implements an automated market maker (AMM) with privacy-preserving features for Bitcoin-related transactions. The contract provides a decentralized liquidity pool where users can swap tokens, add/remove liquidity, and conduct private transactions using commitment-nullifier schemes.

## Features

- **Automated Market Maker (AMM)**: Constant product formula (x * y = k) for token swaps
- **Liquidity Pool Management**: Add and remove liquidity with proportional token distribution
- **Privacy-Preserving Transactions**: Commitment-nullifier scheme for anonymous deposits and withdrawals
- **Fee Collection**: 0.3% trading fees (30 basis points) for liquidity providers
- **Emergency Controls**: Owner-only pause/unpause functionality
- **Slippage Protection**: Minimum output amounts to prevent excessive slippage
- **Multi-token Support**: STX and BTC token pairs

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Clarity Version**: 2
- **Epoch**: 2.5
- **Token Standard**: SIP-010 Fungible Token for LP tokens

### Contract Architecture

- **Pool Token**: Custom fungible token representing liquidity provider shares
- **Reserve Management**: Separate tracking of STX and BTC reserves
- **Privacy Maps**: Commitment-nullifier mapping for private transactions
- **Access Control**: Owner-based permissions for critical functions

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Node.js](https://nodejs.org/) (v16 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd BTCPrivacyPool
```

2. Navigate to the contract directory:
```bash
cd BTCPrivacyPool_contract
```

3. Install dependencies:
```bash
npm install
```

4. Run tests:
```bash
npm test
```

## Usage Examples

### Initialize the Pool

```clarity
;; Initialize with 1000 STX and 500 BTC equivalent
(contract-call? .BTCPrivacyPool initialize-pool u1000 u500)
```

### Add Liquidity

```clarity
;; Add 100 STX and 50 BTC with minimum 70 LP tokens
(contract-call? .BTCPrivacyPool add-liquidity u100 u50 u70)
```

### Remove Liquidity

```clarity
;; Remove 50 LP tokens with minimum 40 STX and 20 BTC
(contract-call? .BTCPrivacyPool remove-liquidity u50 u40 u20)
```

### Swap Tokens

```clarity
;; Swap 10 STX for BTC with minimum 4 BTC output
(contract-call? .BTCPrivacyPool swap-stx-for-btc u10 u4)
```

### Private Deposit

```clarity
;; Make a private deposit with commitment hash
(contract-call? .BTCPrivacyPool private-deposit 0x1234...abcd u100)
```

### Private Withdrawal

```clarity
;; Withdraw privately using nullifier and commitment
(contract-call? .BTCPrivacyPool private-withdraw 0xnull...hash 0x1234...abcd u100)
```

## Contract Functions Documentation

### Public Functions

#### Pool Management

- **`initialize-pool(initial-stx: uint, initial-btc: uint)`**
  - Initializes the liquidity pool with initial reserves
  - Only callable by contract owner
  - Returns: `(response bool uint)`

- **`add-liquidity(stx-amount: uint, btc-amount: uint, min-liquidity: uint)`**
  - Adds liquidity to the pool and mints LP tokens
  - Returns: `(response uint uint)`

- **`remove-liquidity(liquidity-amount: uint, min-stx: uint, min-btc: uint)`**
  - Burns LP tokens and returns underlying assets
  - Returns: `(response {stx: uint, btc: uint} uint)`

#### Trading Functions

- **`swap-stx-for-btc(stx-amount: uint, min-btc-out: uint)`**
  - Swaps STX for BTC using AMM formula
  - Includes 0.3% trading fee
  - Returns: `(response uint uint)`

#### Privacy Functions

- **`private-deposit(commitment: (buff 32), amount: uint)`**
  - Creates a private deposit with commitment hash
  - Returns: `(response (buff 32) uint)`

- **`private-withdraw(nullifier: (buff 32), commitment: (buff 32), amount: uint)`**
  - Withdraws funds privately using nullifier proof
  - Returns: `(response bool uint)`

#### Administrative Functions

- **`toggle-pool-active()`**
  - Emergency pause/unpause function (owner only)
  - Returns: `(response bool uint)`

### Read-Only Functions

- **`get-reserves()`**: Returns current STX and BTC reserves
- **`get-pool-info()`**: Returns pool status and total liquidity
- **`get-user-liquidity(user: principal)`**: Returns user's LP token balance
- **`get-swap-amount(input-amount: uint, input-reserve: uint, output-reserve: uint)`**: Calculates swap output amount
- **`is-nullifier-used(nullifier: (buff 32))`**: Checks if nullifier has been spent
- **`get-commitment(commitment: (buff 32))`**: Returns commitment details

## Deployment Guide

### Local Development

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy contract:
```clarity
::deploy_contract BTCPrivacyPool
```

3. Initialize the pool:
```clarity
(contract-call? .BTCPrivacyPool initialize-pool u1000000 u500000)
```

### Testnet Deployment

1. Configure testnet settings in `settings/Testnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deploy --network testnet
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deploy --network mainnet
```

## Security Notes

### Important Security Considerations

1. **Owner Privileges**: The contract owner has significant control including:
   - Pool initialization
   - Emergency pause/unpause
   - Fee collection address changes

2. **Privacy Limitations**:
   - Privacy features use a basic commitment-nullifier scheme
   - Not zero-knowledge proofs - commitment verification is simplified
   - Nullifier reuse prevention implemented

3. **AMM Risks**:
   - Impermanent loss for liquidity providers
   - Front-running risks on public transactions
   - Slippage on large trades

4. **Smart Contract Risks**:
   - No formal verification conducted
   - Emergency pause mechanism available
   - Fee percentage is hardcoded (0.3%)

### Best Practices

- Always use slippage protection parameters
- Verify transaction parameters before signing
- Monitor pool reserves before large trades
- Keep private keys secure for private transactions
- Test thoroughly on testnet before mainnet deployment

## Testing

Run the test suite:
```bash
npm test
```

Run tests with coverage:
```bash
npm run test:report
```

Watch mode for development:
```bash
npm run test:watch
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## License

This project is licensed under the ISC License.

## Disclaimer

This smart contract is for educational and experimental purposes. It has not been audited. Use at your own risk. Do not use with significant funds without proper security auditing.
# Nexus Digital Asset Exchange

[![Stacks](https://img.shields.io/badge/Stacks-2.1-blue.svg)](https://www.stacks.co/)
[![Clarity](https://img.shields.io/badge/Clarity-Smart%20Contract-orange.svg)](https://clarity-lang.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

Nexus Digital Asset Exchange is a revolutionary decentralized platform built on the Stacks blockchain that enables seamless trading, fractionalization, and yield generation of digital assets through innovative blockchain technology and sophisticated economic mechanisms.

The platform transforms how digital assets are owned, traded, and monetized by introducing a comprehensive ecosystem that supports both full and fractional ownership models. Users can mint unique digital assets with customizable collateral requirements, participate in a decentralized marketplace with automated fee distribution, and earn passive income through sophisticated staking mechanisms.

## Key Features

### 🎨 **Digital Asset Minting**

- Mint unique digital assets with collateral backing
- Customizable collateral requirements (minimum 150% ratio)
- Secure URI-based metadata storage
- Built-in overflow protection and validation

### 🏪 **Decentralized Marketplace**

- List assets for sale with custom pricing
- Automated fee distribution (2.5% protocol fee)
- Secure ownership transfer mechanisms
- Protection against staked asset trading

### 📊 **Fractional Ownership System**

- Split asset ownership into fractional shares
- Transfer shares between users seamlessly
- Democratized access to high-value digital assets
- Transparent ownership tracking

### 💰 **Yield Generation & Staking**

- Stake assets to earn passive income
- 5% annual yield rate on staked assets
- Block-based reward calculation
- Automated reward distribution

### 🔒 **Security Features**

- Comprehensive error handling
- Owner-only operations
- Safe mathematical operations
- Collateral-backed asset creation

## Architecture

### Smart Contract Structure

```
nexus-digital.clar
├── Constants & Error Definitions
├── Protocol Configuration Variables
├── Data Storage Maps
│   ├── tokens (Core asset information)
│   ├── token-listings (Marketplace data)
│   ├── fractional-ownership (Share tracking)
│   └── staking-rewards (Yield management)
├── Private Utility Functions
├── Core NFT Functionality
├── Decentralized Marketplace Functions
├── Fractional Ownership System
├── Yield Generation & Staking Mechanics
└── Read-Only Query Functions
```

### Data Models

#### Token Structure

```clarity
{
  owner: principal,
  uri: (string-ascii 256),
  collateral: uint,
  is-staked: bool,
  stake-timestamp: uint,
  fractional-shares: uint
}
```

#### Marketplace Listing

```clarity
{
  price: uint,
  seller: principal,
  active: bool
}
```

#### Fractional Ownership

```clarity
{
  token-id: uint,
  owner: principal,
  shares: uint
}
```

#### Staking Rewards

```clarity
{
  accumulated-yield: uint,
  last-claim: uint
}
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Node.js](https://nodejs.org/) (v16 or higher)
- [Stacks CLI](https://docs.stacks.co/build-apps/references/stacks-cli)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/luc-effiong/nexus-digital.git
   cd nexus-digital
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Initialize Clarinet project**

   ```bash
   clarinet check
   ```

### Development Environment Setup

1. **Start local blockchain**

   ```bash
   clarinet integrate
   ```

2. **Run tests**

   ```bash
   clarinet test
   ```

3. **Format code**

   ```bash
   clarinet fmt --in-place
   ```

## Usage Examples

### Minting a Digital Asset

```clarity
;; Mint an NFT with 1000 STX collateral
(contract-call? .nexus-digital mint-nft 
  "https://example.com/metadata/1.json" 
  u1000)
```

### Listing an Asset for Sale

```clarity
;; List token #1 for 5000 STX
(contract-call? .nexus-digital list-nft u1 u5000)
```

### Purchasing an Asset

```clarity
;; Purchase token #1
(contract-call? .nexus-digital purchase-nft u1)
```

### Staking for Yield

```clarity
;; Stake token #1 to earn rewards
(contract-call? .nexus-digital stake-nft u1)
```

### Transferring Fractional Shares

```clarity
;; Transfer 100 shares of token #1 to recipient
(contract-call? .nexus-digital transfer-shares 
  u1 
  'SP1234567890ABCDEF 
  u100)
```

## API Reference

### Public Functions

| Function | Parameters | Description |
|----------|------------|-------------|
| `mint-nft` | `uri`, `collateral` | Mints a new digital asset with collateral backing |
| `transfer-nft` | `token-id`, `recipient` | Transfers asset ownership |
| `list-nft` | `token-id`, `price` | Lists asset for sale on marketplace |
| `purchase-nft` | `token-id` | Purchases a listed asset |
| `transfer-shares` | `token-id`, `recipient`, `share-amount` | Transfers fractional shares |
| `stake-nft` | `token-id` | Stakes asset to earn yield |
| `unstake-nft` | `token-id` | Unstakes asset and claims rewards |

### Read-Only Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `get-token-info` | `token-id` | Token data | Retrieves complete token information |
| `get-listing` | `token-id` | Listing data | Retrieves marketplace listing details |
| `get-fractional-shares` | `token-id`, `owner` | Share data | Retrieves fractional ownership info |
| `get-staking-rewards` | `token-id` | Reward data | Retrieves staking rewards data |
| `calculate-rewards` | `token-id` | Calculated rewards | Calculates current accumulated rewards |

### Configuration Variables

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `min-collateral-ratio` | 150% | Minimum collateral ratio for minting |
| `protocol-fee` | 2.5% | Marketplace transaction fee |
| `yield-rate` | 5% | Annual yield rate for staked assets |

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | `err-owner-only` | Operation restricted to contract owner |
| u101 | `err-not-token-owner` | Caller is not the token owner |
| u102 | `err-insufficient-balance` | Insufficient balance for operation |
| u103 | `err-invalid-token` | Token does not exist |
| u104 | `err-listing-not-found` | Marketplace listing not found |
| u105 | `err-invalid-price` | Invalid price specified |
| u106 | `err-insufficient-collateral` | Insufficient collateral provided |
| u107 | `err-already-staked` | Asset is already staked |
| u108 | `err-not-staked` | Asset is not currently staked |
| u109 | `err-invalid-percentage` | Invalid percentage value |
| u110 | `err-invalid-uri` | Invalid URI format |
| u111 | `err-invalid-recipient` | Invalid recipient address |
| u112 | `err-overflow` | Arithmetic overflow detected |

## Testing

The project includes comprehensive test coverage for all core functionality:

```bash
# Run all tests
clarinet test

# Run specific test file
clarinet test tests/nexus-digital.test.ts

# Run tests with coverage
clarinet test --coverage
```

### Test Coverage Areas

- ✅ Asset minting and validation
- ✅ Ownership transfers
- ✅ Marketplace operations
- ✅ Fractional ownership system
- ✅ Staking and reward mechanisms
- ✅ Error handling and edge cases
- ✅ Security validations

## Deployment

### Local Deployment (Devnet)

```bash
clarinet deploy --devnet
```

### Testnet Deployment

```bash
clarinet deploy --testnet
```

### Mainnet Deployment

```bash
clarinet deploy --mainnet
```

## Security Considerations

- **Collateral Requirements**: All assets require 150% minimum collateral ratio
- **Ownership Verification**: Strict ownership checks for all operations
- **Staking Restrictions**: Staked assets cannot be transferred or sold
- **Overflow Protection**: Safe arithmetic operations throughout
- **Input Validation**: Comprehensive validation of all user inputs

## Contributing

We welcome contributions to the Nexus Digital Asset Exchange! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices
- Maintain comprehensive test coverage
- Use clear, descriptive function and variable names
- Include detailed comments for complex logic
- Ensure all tests pass before submitting PRs

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Roadmap

### Phase 1: Core Platform ✅

- [x] Basic NFT minting and transfers
- [x] Marketplace functionality
- [x] Fractional ownership system
- [x] Staking mechanisms

### Phase 2: Enhanced Features 🚧

- [ ] Advanced yield strategies
- [ ] Governance token integration
- [ ] Cross-chain compatibility
- [ ] Mobile application

### Phase 3: Ecosystem Expansion 📋

- [ ] Third-party integrations
- [ ] Advanced analytics dashboard
- [ ] Institutional features
- [ ] Automated market making

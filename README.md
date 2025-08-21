# Credora Protocol

[![Stacks](https://img.shields.io/badge/Stacks-3.0-purple)](https://stacks.org)
[![Clarity](https://img.shields.io/badge/Clarity-3.0-blue)](https://clarity-lang.org)
[![License](https://img.shields.io/badge/License-ISC-green)](LICENSE)

A Bitcoin-secured reputation and membership protocol built on Stacks that transforms social engagement into measurable on-chain capital.

## Overview

Credora introduces a decentralized reputation economy where social credibility and creator value are algorithmically quantified and immutably secured by Bitcoin. The protocol leverages Clarity smart contracts to power dynamic reputation scoring, NFT-based certifications, tiered membership governance, and creator monetization with transparent incentives.

## Key Features

- **Algorithmic Reputation System**: Dynamic scoring with natural decay to ensure active participation
- **NFT-Based Certifications**: Immutable certificates for reputation and community membership
- **Creator Economy**: Transparent tipping and reward distribution in STX tokens
- **Tiered Membership**: Multi-level access system with customizable benefits
- **Bitcoin Security**: Leverages Stacks L2 for Bitcoin-backed smart contract execution
- **Anti-Spam Protection**: Built-in cooldown periods and validation mechanisms

## Architecture

### System Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   User Profiles │    │  Creator Economy │    │  NFT Certificates│
│                 │    │                 │    │                 │
│ • Reputation    │◄──►│ • Tipping       │◄──►│ • Reputation    │
│ • Activity      │    │ • Rewards       │    │ • Membership    │
│ • Earnings      │    │ • Settings      │    │ • Metadata      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌─────────────────────────────────────────────────┐
         │            Engagement Tracking                  │
         │                                                 │
         │ • Like/Share/Comment/Follow                     │
         │ • Cooldown Management                           │
         │ • History Recording                             │
         └─────────────────────────────────────────────────┘
```

### Contract Architecture

The Credora Protocol consists of several interconnected components:

#### Core Data Structures

1. **User Profiles**: Store reputation scores, activity metrics, and NFT associations
2. **Creator Settings**: Manage reward thresholds and distribution parameters
3. **Engagement History**: Track all user interactions with anti-spam measures
4. **Membership Tiers**: Define access levels and benefits
5. **NFT Metadata**: Store certificate information and ownership records

#### Smart Contract Modules

```
credora.clar (Main Contract)
├── User Management
│   ├── Profile initialization
│   ├── Reputation calculation
│   └── Activity tracking
├── Creator Economy
│   ├── Tipping mechanism
│   ├── Reward distribution
│   └── Settings management
├── NFT Certification
│   ├── Reputation certificates
│   ├── Membership certificates
│   └── Metadata management
├── Engagement System
│   ├── Social interactions
│   ├── Spam prevention
│   └── History tracking
└── Administration
    ├── Tier management
    ├── Contract controls
    └── Emergency functions
```

## Data Flow

### Reputation Scoring Flow

```
User Engagement → Reputation Points → Decay Calculation → Current Score
       │                │                    │               │
       └── Cooldown ─────┴─── Validation ────┴─── NFT Mint ──┘
```

### Creator Reward Flow

```
Tip/Engagement → Validation → STX Transfer → Reputation Update → Reward Distribution
       │              │            │              │                     │
       └── Amount ─────┴─── Anti ───┴─── Creator ──┴─── Both Parties ────┘
           Check          Spam       Account        Get Points
```

### NFT Certification Flow

```
Reputation Check → Minimum Threshold → NFT Mint → Metadata Storage → Profile Update
       │                  │              │             │               │
       └── Current ────────┴─── 500+ ─────┴─── Unique ──┴─── On-chain ──┘
           Score              Points        Token ID       Certificate
```

## Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/steve-enoch/credora.git
   cd credora
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run tests**

   ```bash
   npm test
   ```

4. **Check contracts**

   ```bash
   clarinet check
   ```

5. **Deploy locally**

   ```bash
   clarinet integrate
   ```

## Usage

### For Users

#### Initialize Profile

```clarity
(contract-call? .credora initialize-user-profile)
```

#### Engage with Creators

```clarity
(contract-call? .credora engage-with-creator 'SP1ABC... "like")
(contract-call? .credora tip-creator 'SP1ABC... u1000000) ;; 1 STX
```

#### Mint Certificates

```clarity
;; Requires 500+ reputation points
(contract-call? .credora mint-reputation-certificate)

;; Requires 1000+ reputation points
(contract-call? .credora mint-membership-certificate)
```

### For Creators

#### Setup Creator Profile

```clarity
(contract-call? .credora setup-creator-profile u5000000 u100000)
;; threshold: 5 STX, reward-per-engagement: 0.1 STX
```

#### Update Settings

```clarity
(contract-call? .credora update-creator-settings u10000000 u200000)
```

#### Toggle Status

```clarity
(contract-call? .credora toggle-creator-status)
```

## API Reference

### Read-Only Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `get-user-profile` | Retrieve user profile data | `(optional profile)` |
| `get-current-reputation` | Get current reputation with decay | `(response uint uint)` |
| `get-creator-settings` | Retrieve creator configuration | `(optional settings)` |
| `calculate-tier-for-reputation` | Calculate membership tier | `uint` |
| `get-membership-tier` | Get tier configuration | `(optional tier-info)` |

### Public Functions

| Function | Description | Parameters |
|----------|-------------|------------|
| `initialize-user-profile` | Create new user profile | None |
| `tip-creator` | Send STX tip to creator | `creator: principal, amount: uint` |
| `engage-with-creator` | Record social engagement | `creator: principal, type: string-ascii` |
| `mint-reputation-certificate` | Create reputation NFT | None |
| `mint-membership-certificate` | Create membership NFT | None |

## Configuration

### Protocol Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `REPUTATION-DECAY-PERIOD` | 144 blocks | ~24 hours reputation decay |
| `ENGAGEMENT-COOLDOWN` | 6 blocks | ~1 hour engagement cooldown |
| `MIN-TIP-AMOUNT` | 1,000,000 µSTX | Minimum tip (1 STX) |
| `MAX-REPUTATION-SCORE` | 10,000 | Maximum reputation cap |

### Membership Tiers

| Tier | Name | Min Reputation | Access Level |
|------|------|----------------|--------------|
| 1 | Bronze | 1,000 | Essential access |
| 2 | Silver | 2,000 | Enhanced access |
| 3 | Gold | 5,000 | Premium access |
| 4 | Platinum | 8,000 | Elite access |

## Security Features

- **Access Control**: Owner-only administrative functions
- **Input Validation**: Comprehensive parameter checking
- **Anti-Spam**: Cooldown periods and duplicate prevention
- **Emergency Controls**: Contract pause and emergency withdrawal
- **Overflow Protection**: Safe arithmetic operations
- **State Consistency**: Atomic transaction handling

## Testing

Run the comprehensive test suite:

```bash
# Run all tests
npm test

# Run with coverage report
npm run test:report

# Watch mode for development
npm run test:watch
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices
- Write comprehensive tests
- Document all public functions
- Ensure security review for critical changes

## Roadmap

- [ ] Integration with Stacks Web3 wallets
- [ ] Advanced reputation algorithms
- [ ] Multi-token support
- [ ] Governance mechanisms
- [ ] Cross-chain bridges
- [ ] Mobile SDK development

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

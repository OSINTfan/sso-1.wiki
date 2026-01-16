Welcome to the sso-1 wiki!

# SSO-1: Standardized Verifiable Signal Oracle

SSO-1 is a protocol for publishing and verifying cryptographically attested trading signals on Solana.

---

## Quick Links

| Resource | Description |
|----------|-------------|
| [Specification](../blob/main/SPEC.md) | Normative protocol specification |
| [Architecture](../blob/main/ARCHITECTURE.md) | Technical design document |
| [Security Policy](../blob/main/SECURITY.md) | Vulnerability reporting |
| [Contributing](../blob/main/CONTRIBUTING.md) | How to contribute |

---

## What is SSO-1?

SSO-1 solves a simple problem: **how do you trust a trading signal?**

Traditional signal providers ask you to trust them. SSO-1 replaces trust with cryptographic verification:

1. Signals are computed inside a **Trusted Execution Environment** (AMD SEV-SNP)
2. The TEE produces a cryptographic **attestation** proving the computation occurred
3. The attestation is verified **on-chain** before the signal is stored
4. Consumers read signals knowing they came from audited, tamper-proof code

---

## Core Concepts

### Signal Structure

Every signal contains three components:

| Component | Description |
|-----------|-------------|
| **MarketContext** | Objective market data (price, volume, liquidity) |
| **SignalAssessment** | Subjective interpretation (direction, confidence, validity) |
| **TeeReceipt** | Cryptographic proof of TEE execution |

### Slot-Relative Validity

Signals expire based on Solana slots, not wall-clock time:

```
valid_until_slot = 12345678
current_slot     = 12345670
                   ────────
remaining        = 8 slots (~3.2 seconds)
```

This is enforced on-chain. Expired signals cannot be submitted or updated.

### Signal Types

| Type | Description |
|------|-------------|
| MOMENTUM | Trend continuation |
| MEAN_REVERSION | Counter-trend |
| VOLATILITY | Vol regime detection |
| LIQUIDITY | Liquidity conditions |
| BREAKOUT | Range/level breakout |
| RISK | Risk-on/risk-off regime |
| CORRELATION | Cross-asset correlation |
| ARBITRAGE | Pricing inefficiency |
| SENTIMENT | Sentiment-derived |

---

## For Consumers

Consuming SSO-1 signals:

1. **Find a provider** - Each provider publishes their `mr_enclave` (enclave measurement)
2. **Verify the enclave** - Audit or review third-party audits of the enclave code
3. **Read signals** - Fetch from the provider's `SignalAccount` PDA
4. **Check validity** - Ensure `current_slot <= valid_until_slot`

```rust
// Pseudo-code for consuming a signal
let signal = SignalAccount::fetch(provider_pda)?;

require!(
    clock.slot <= signal.signal_assessment.valid_until_slot,
    "Signal expired"
);

match signal.signal_assessment.direction {
    Direction::Long => { /* ... */ },
    Direction::Short => { /* ... */ },
    Direction::Neutral => { /* ... */ },
}
```

---

## For Providers

Becoming an SSO-1 provider:

1. **Build your model** - Implement scoring logic in the TEE function
2. **Deploy enclave** - Build and deploy to Switchboard V3
3. **Register on-chain** - Call `register_provider` with your enclave measurement
4. **Publish signals** - TEE function submits signals via `submit_signal`

See the [Provider Guide](Provider-Guide) for detailed setup instructions.

---

## Protocol Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `min_validity_slots` | 10 | Minimum signal validity (~4s) |
| `max_validity_slots` | 1000 | Maximum signal validity (~6.6min) |
| `min_source_count` | 1 | Minimum data sources required |
| `min_confidence_bps` | 5000 | Minimum confidence (50%) |

---

## Repository Structure

```
sso-1/
├── oracle/
│   ├── onchain/           # Solana program (Rust/Anchor)
│   └── offchain/          # TEE function (Python)
├── tests/                 # Integration tests
├── config/                # Configuration templates
├── scripts/               # Deployment & utility scripts
├── SPEC.md                # Protocol specification
├── ARCHITECTURE.md        # Technical design
└── README.md              # Project overview
```

---

## Links

- [GitHub Repository](https://github.com/OSINTfan/sso-1)
- [Switchboard V3 Documentation](https://docs.switchboard.xyz/)
- [AMD SEV-SNP Overview](https://www.amd.com/en/developer/sev.html)
- [Anchor Framework](https://book.anchor-lang.com/)

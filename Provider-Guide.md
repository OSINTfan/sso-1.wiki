# Provider Guide

This guide covers how to become an SSO-1 signal provider.

---

## Overview

As a provider, you:

1. Build a scoring model that runs inside a TEE
2. Deploy the model as a Switchboard V3 function
3. Register on-chain with your enclave measurement
4. Publish signals that consumers can verify and use

---

## Prerequisites

- Rust toolchain (for on-chain program)
- Python 3.11+ (for TEE function)
- Docker (for building enclave container)
- Solana CLI
- Anchor CLI
- Switchboard CLI

```bash
# Verify installations
rustc --version
python3 --version
docker --version
solana --version
anchor --version
sb --version
```

---

## Step 1: Clone and Setup

```bash
git clone https://github.com/YOUR_USERNAME/sso-1.git
cd sso-1

# Copy config templates
cp config/oracle.example.toml config/oracle.toml
cp config/switchboard.example.yaml config/switchboard.yaml

# Install Python dependencies
cd oracle/offchain/function
pip install -r requirements.txt
```

---

## Step 2: Implement Your Scoring Model

Edit `oracle/offchain/scoring/__init__.py`:

```python
def compute_confidence(
    source_count: int,
    liquidity_depth: int,
    volatility: int,
    config: ScoringConfig,
) -> int:
    """
    Implement your confidence computation.

    Returns: Confidence score 0-10000 (basis points)
    """
    # YOUR LOGIC HERE
    # Example:
    base_confidence = min(source_count * 2000, 6000)
    liquidity_bonus = min(liquidity_depth // 100_000, 2000)
    volatility_penalty = min(volatility // 100, 2000)

    return max(0, min(10000, base_confidence + liquidity_bonus - volatility_penalty))


def compute_direction(
    price: int,
    volume: int,
    volatility: int,
    signal_type: SignalType,
) -> Direction:
    """
    Implement your direction computation.

    Returns: Direction.LONG, Direction.SHORT, or Direction.NEUTRAL
    """
    # YOUR LOGIC HERE
    pass


def compute_magnitude(
    price: int,
    volume: int,
    volatility: int,
    direction: Direction,
    config: ScoringConfig,
) -> int:
    """
    Implement your magnitude computation.

    Returns: Magnitude score 0-10000 (basis points)
    """
    # YOUR LOGIC HERE
    pass
```

**Important**: Your scoring logic is proprietary. It executes only inside the TEE and is never exposed.

---

## Step 3: Build the TEE Container

```bash
cd oracle/offchain/function

# Build Docker image
docker build -t sso1-function:latest .

# Tag for your registry
docker tag sso1-function:latest ghcr.io/YOUR_USERNAME/sso1-function:latest
```

---

## Step 4: Get Enclave Measurement

After building, extract the `mr_enclave` measurement:

```bash
# This varies by TEE platform - for Switchboard:
sb function build --measure

# Output example:
# mr_enclave: 0x7a8b9c...  (32 bytes hex)
```

Save this value - you'll register it on-chain.

---

## Step 5: Deploy to Switchboard

```bash
# Create attestation queue (or use existing)
sb attestation-queue create \
  --keypair ~/.config/solana/id.json \
  --cluster devnet

# Create function
sb function create \
  --keypair ~/.config/solana/id.json \
  --cluster devnet \
  --container ghcr.io/YOUR_USERNAME/sso1-function:latest \
  --containerRegistry ghcr
```

Note the function account address from the output.

---

## Step 6: Register On-Chain

```bash
# Using Anchor or direct RPC

# Initialize config (if you're the first/admin)
anchor run initialize_config

# Register as provider
anchor run register_provider -- \
  --name "YourProviderName" \
  --mr-enclave <your_mr_enclave_hex>
```

Or via TypeScript:

```typescript
import { Program } from "@coral-xyz/anchor";
import { SsoSignal } from "./types/sso_signal";

const program = new Program<SsoSignal>(idl, programId, provider);

// Register provider
await program.methods
  .registerProvider(
    Array.from(Buffer.from("YourProviderName".padEnd(32, "\0"))),
    Array.from(Buffer.from(mrEnclave, "hex"))
  )
  .accounts({
    config: configPda,
    provider: providerPda,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

---

## Step 7: Submit Signals

Signals are submitted by the TEE function automatically when triggered. The flow:

1. Consumer (or cron) triggers Switchboard function
2. Function executes in TEE
3. TEE computes signal from market data
4. TEE generates attestation
5. Function submits transaction with signal + attestation
6. On-chain program verifies and stores

The `main.py` orchestrates this:

```python
async def main():
    # Fetch market data
    market_context = await fetch_market_data()

    # Compute signal (your proprietary logic)
    assessment = score_market_context(market_context)

    # Generate TEE attestation
    tee_receipt = generate_attestation(market_context, assessment)

    # Submit on-chain
    await submit_signal(market_context, assessment, tee_receipt)
```

---

## Step 8: Update Enclave (Versioning)

When you update your model:

1. Build new container with updated logic
2. Get new `mr_enclave` measurement
3. Add new enclave to on-chain allowlist:

```typescript
await program.methods
  .addEnclave(Array.from(Buffer.from(newMrEnclave, "hex")))
  .accounts({
    provider: providerPda,
    authority: wallet.publicKey,
  })
  .rpc();
```

4. Deploy new container to Switchboard
5. (Optional) Remove old enclave after transition period:

```typescript
await program.methods
  .removeEnclave(Array.from(Buffer.from(oldMrEnclave, "hex")))
  .accounts({
    provider: providerPda,
    authority: wallet.publicKey,
  })
  .rpc();
```

---

## Configuration Reference

`config/oracle.toml`:

```toml
[network]
cluster = "devnet"              # devnet | mainnet-beta
rpc_url = "https://api.devnet.solana.com"

[signal]
default_validity_slots = 25     # ~10 seconds
max_validity_slots = 100        # ~40 seconds

[market_context]
min_data_sources = 2            # Require 2+ sources

[tee]
platform = "amd-sev-snp"

[logging]
level = "info"
```

---

## Testing

```bash
# Run unit tests
cd oracle/offchain
python -m pytest tests/ -v

# Run integration tests (requires devnet)
cd ../..
make test-integration
```

---

## Checklist

- [ ] Scoring logic implemented in `scoring/__init__.py`
- [ ] Docker container builds successfully
- [ ] `mr_enclave` measurement extracted
- [ ] Container pushed to registry
- [ ] Switchboard function created
- [ ] Provider registered on-chain
- [ ] Enclave added to allowlist
- [ ] Test signal submission works
- [ ] Monitor logs for errors

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `EnclaveNotAllowed` | Your `mr_enclave` isn't in your allowlist. Run `addEnclave`. |
| `SignalExpired` | `valid_until_slot` is in the past. Check your validity calculation. |
| `InsufficientConfidence` | Confidence below protocol minimum (50%). Check scoring logic. |
| `StaleMarketData` | Market data too old. Check data source latency. |
| `ProviderNotActive` | Provider was deactivated. Re-register or contact admin. |

---

## Next Steps

- [Consumer Guide](Consumer-Guide) - How consumers use your signals
- [Specification](../blob/main/SPEC.md) - Full protocol spec
- [Architecture](../blob/main/ARCHITECTURE.md) - Technical design

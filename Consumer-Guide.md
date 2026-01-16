# Consumer Guide

This guide covers how to consume SSO-1 verified signals in your application.

---

## Overview

As a consumer, you:

1. Find a signal provider
2. Verify their enclave measurement (optional but recommended)
3. Read signals from their on-chain account
4. Check signal validity before using
5. Act on the signal (trade, rebalance, alert, etc.)

---

## Prerequisites

- Solana RPC access
- Basic understanding of PDAs
- Client SDK (TypeScript, Python, or Rust)

---

## Step 1: Find a Provider

Providers register on-chain. You can discover them by:

**Option A: Known provider address**
```typescript
const providerAuthority = new PublicKey("ProviderPubkeyHere...");
```

**Option B: Query provider registry**
```typescript
const providers = await program.account.providerRegistry.all();

for (const p of providers) {
  console.log(`Provider: ${p.account.authority.toBase58()}`);
  console.log(`  Name: ${Buffer.from(p.account.name).toString().replace(/\0/g, "")}`);
  console.log(`  Active: ${p.account.isActive}`);
  console.log(`  Signal Count: ${p.account.signalCount.toString()}`);
  console.log(`  Enclaves: ${p.account.enclaveCount}`);
}
```

---

## Step 2: Verify the Enclave (Recommended)

Before trusting a provider's signals, verify their enclave:

1. **Get their `mr_enclave`** from on-chain:
```typescript
const providerPda = PublicKey.findProgramAddressSync(
  [Buffer.from("provider"), providerAuthority.toBuffer()],
  programId
)[0];

const provider = await program.account.providerRegistry.fetch(providerPda);
const mrEnclave = Buffer.from(provider.allowedEnclaves[0]).toString("hex");
console.log(`mr_enclave: ${mrEnclave}`);
```

2. **Check against audits**: Reputable providers publish their enclave code and audit reports. The `mr_enclave` is a hash of the code - verify it matches the audited version.

3. **Trust decision**: You decide whether to trust signals from this enclave based on:
   - Audit status
   - Provider reputation
   - Your risk tolerance

---

## Step 3: Derive Signal Account PDA

Each signal has a unique PDA:

```typescript
const signalId = Buffer.from("your-signal-id-here", "utf8"); // 32 bytes

const signalPda = PublicKey.findProgramAddressSync(
  [
    Buffer.from("signal"),
    providerAuthority.toBuffer(),
    signalId,
  ],
  programId
)[0];
```

Or for a known asset pair, providers typically use deterministic signal IDs:

```typescript
import { createHash } from "crypto";

const assetPair = "SOL/USDC";
const signalId = createHash("sha256").update(assetPair).digest();

const signalPda = PublicKey.findProgramAddressSync(
  [Buffer.from("signal"), providerAuthority.toBuffer(), signalId],
  programId
)[0];
```

---

## Step 4: Read the Signal

### TypeScript (Anchor)

```typescript
import { Program } from "@coral-xyz/anchor";
import { SsoSignal } from "./types/sso_signal";

const program = new Program<SsoSignal>(idl, programId, provider);

// Fetch signal account
const signal = await program.account.signalAccount.fetch(signalPda);

console.log("Signal Data:");
console.log(`  Provider: ${signal.provider.toBase58()}`);
console.log(`  Status: ${Object.keys(signal.status)[0]}`);
console.log(`  Direction: ${Object.keys(signal.signalAssessment.direction)[0]}`);
console.log(`  Strength: ${signal.signalAssessment.strengthBps / 100}%`);
console.log(`  Confidence: ${signal.signalAssessment.confidenceBps / 100}%`);
console.log(`  Valid Until Slot: ${signal.signalAssessment.validUntilSlot.toString()}`);
console.log(`  Updated At: ${signal.updatedAtSlot.toString()}`);
```

### Python

```python
from solders.pubkey import Pubkey
from anchorpy import Program

program = Program(idl, program_id, provider)

signal = await program.account["SignalAccount"].fetch(signal_pda)

print(f"Direction: {signal.signal_assessment.direction}")
print(f"Confidence: {signal.signal_assessment.confidence_bps / 100}%")
print(f"Valid Until: {signal.signal_assessment.valid_until_slot}")
```

### Rust (on-chain CPI)

```rust
use anchor_lang::prelude::*;

#[derive(Accounts)]
pub struct ConsumeSignal<'info> {
    /// Signal account to read
    pub signal: Account<'info, SignalAccount>,
}

pub fn consume_signal(ctx: Context<ConsumeSignal>) -> Result<()> {
    let signal = &ctx.accounts.signal;
    let clock = Clock::get()?;

    // Check validity
    require!(
        signal.status == SignalStatus::Active,
        ErrorCode::SignalNotActive
    );
    require!(
        clock.slot <= signal.signal_assessment.valid_until_slot,
        ErrorCode::SignalExpired
    );

    // Use the signal
    match signal.signal_assessment.direction {
        Direction::Long => {
            msg!("Signal: LONG with {}% confidence",
                signal.signal_assessment.confidence_bps / 100);
        },
        Direction::Short => {
            msg!("Signal: SHORT with {}% confidence",
                signal.signal_assessment.confidence_bps / 100);
        },
        Direction::Neutral => {
            msg!("Signal: NEUTRAL");
        },
    }

    Ok(())
}
```

---

## Step 5: Check Validity

**Critical**: Always check validity before acting on a signal.

```typescript
const slot = await connection.getSlot();
const validUntil = signal.signalAssessment.validUntilSlot.toNumber();

if (slot > validUntil) {
  console.log("Signal EXPIRED - do not use");
  return;
}

const remainingSlots = validUntil - slot;
const remainingSeconds = remainingSlots * 0.4; // ~400ms per slot

console.log(`Signal valid for ${remainingSlots} slots (~${remainingSeconds.toFixed(1)}s)`);
```

---

## Step 6: Interpret Signal Fields

### Direction

| Value | Meaning | Typical Action |
|-------|---------|----------------|
| `Long` | Bullish bias | Buy / increase position |
| `Short` | Bearish bias | Sell / decrease position |
| `Neutral` | No directional bias | Hold / reduce exposure |

### Strength (0-10000 bps)

How strong the signal is:

| Range | Interpretation |
|-------|----------------|
| 0-2500 | Weak signal |
| 2500-5000 | Moderate signal |
| 5000-7500 | Strong signal |
| 7500-10000 | Very strong signal |

### Confidence (0-10000 bps)

How confident the model is:

| Range | Interpretation |
|-------|----------------|
| 0-5000 | Low confidence (below protocol minimum) |
| 5000-7000 | Acceptable confidence |
| 7000-8500 | Good confidence |
| 8500-10000 | High confidence |

### Suggested Size (0-10000 bps)

Suggested position size as percentage of portfolio:

```typescript
const suggestedSizePct = signal.signalAssessment.suggestedSizeBps / 100;
console.log(`Suggested position: ${suggestedSizePct}% of portfolio`);
```

### Risk Score (0-10000 bps)

Higher = more risk:

| Range | Interpretation |
|-------|----------------|
| 0-3000 | Low risk |
| 3000-6000 | Moderate risk |
| 6000-8000 | High risk |
| 8000-10000 | Very high risk |

---

## Step 7: Subscribe to Updates

For real-time signal updates:

### WebSocket Subscription

```typescript
const subscriptionId = connection.onAccountChange(
  signalPda,
  (accountInfo, context) => {
    const signal = program.coder.accounts.decode(
      "SignalAccount",
      accountInfo.data
    );

    console.log(`Signal updated at slot ${context.slot}`);
    console.log(`New direction: ${Object.keys(signal.signalAssessment.direction)[0]}`);

    // Trigger your logic
    handleSignalUpdate(signal);
  },
  "confirmed"
);

// Later: unsubscribe
connection.removeAccountChangeListener(subscriptionId);
```

### Polling (simpler)

```typescript
setInterval(async () => {
  const signal = await program.account.signalAccount.fetch(signalPda);
  const slot = await connection.getSlot();

  if (slot <= signal.signalAssessment.validUntilSlot.toNumber()) {
    handleSignalUpdate(signal);
  }
}, 5000); // Every 5 seconds
```

---

## Example: Simple Trading Bot

```typescript
async function tradingBot() {
  const signal = await program.account.signalAccount.fetch(signalPda);
  const slot = await connection.getSlot();

  // Check validity
  if (slot > signal.signalAssessment.validUntilSlot.toNumber()) {
    console.log("Signal expired, skipping");
    return;
  }

  // Check confidence threshold
  const confidence = signal.signalAssessment.confidenceBps;
  if (confidence < 7000) {
    console.log(`Confidence too low: ${confidence / 100}%`);
    return;
  }

  // Check signal is active
  if (!signal.status.active) {
    console.log("Signal not active");
    return;
  }

  // Act on direction
  const direction = Object.keys(signal.signalAssessment.direction)[0];
  const strength = signal.signalAssessment.strengthBps;

  switch (direction) {
    case "long":
      if (strength > 5000) {
        console.log("Executing BUY order");
        // await executeBuy(...);
      }
      break;

    case "short":
      if (strength > 5000) {
        console.log("Executing SELL order");
        // await executeSell(...);
      }
      break;

    case "neutral":
      console.log("Neutral signal - holding");
      break;
  }
}

// Run every 10 seconds
setInterval(tradingBot, 10000);
```

---

## Verifying TEE Attestation (Advanced)

For maximum security, verify the TEE receipt:

```typescript
const signal = await program.account.signalAccount.fetch(signalPda);
const teeReceipt = signal.teeReceipt;

// 1. Check platform
const platform = Object.keys(teeReceipt.platform)[0];
if (platform !== "amdSevSnp") {
  throw new Error("Unsupported TEE platform");
}

// 2. Check mr_enclave is in provider's allowlist
const provider = await program.account.providerRegistry.fetch(providerPda);
const mrEnclave = Buffer.from(teeReceipt.mrEnclave);

const isAllowed = provider.allowedEnclaves
  .slice(0, provider.enclaveCount)
  .some(e => Buffer.from(e).equals(mrEnclave));

if (!isAllowed) {
  throw new Error("Enclave not in provider allowlist");
}

// 3. Verify signature (optional - already verified on-chain)
// The on-chain program verified this at submission time
```

---

## Error Handling

| Error | Cause | Solution |
|-------|-------|----------|
| Account not found | Signal doesn't exist | Check PDA derivation, provider may not have submitted yet |
| Signal expired | `current_slot > valid_until_slot` | Wait for provider to submit new signal |
| Signal revoked | Provider revoked the signal | Find alternative signal or provider |
| Deserialization error | Account data corrupted or wrong program | Verify program ID and IDL version |

---

## Best Practices

1. **Always check validity** before acting on signals
2. **Set confidence thresholds** - don't act on low-confidence signals
3. **Use WebSocket subscriptions** for time-sensitive applications
4. **Verify enclave measurements** for providers you don't fully trust
5. **Handle expiration gracefully** - signals are short-lived by design
6. **Monitor multiple providers** if available for redundancy

---

## Next Steps

- [Provider Guide](Provider-Guide) - Become a signal provider
- [Specification](../blob/main/SPEC.md) - Full protocol spec
- [Architecture](../blob/main/ARCHITECTURE.md) - Technical design

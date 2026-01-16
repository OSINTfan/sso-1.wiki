# Frequently Asked Questions

---

## General

### What is SSO-1?

SSO-1 (Standardized Signal Oracle v1) is a protocol for publishing verifiable trading signals on Solana. Signals are computed inside Trusted Execution Environments (TEEs) and verified on-chain, providing cryptographic proof that the signal came from audited, tamper-proof code.

### How is this different from a price oracle?

Price oracles (Pyth, Switchboard, Chainlink) provide **objective data** - the current price of an asset.

SSO-1 provides **subjective assessments** - a signal derived from market data by a proprietary model. The signal includes direction (long/short/neutral), confidence, strength, and validity period.

| | Price Oracle | SSO-1 |
|---|---|---|
| Output | Price | Trading signal |
| Objectivity | Objective fact | Subjective assessment |
| Model | Aggregation | Proprietary |
| Trust | Data sources | TEE attestation |

### Why use TEEs?

TEEs (Trusted Execution Environments) provide:

1. **Confidentiality** - Model weights stay secret
2. **Integrity** - Computation can't be tampered with
3. **Attestation** - Proof that specific code ran

This allows providers to monetize proprietary models without revealing them.

### What TEE platforms are supported?

SSO-1 v1.2 requires **AMD SEV-SNP**. Intel TDX support is reserved for future versions.

---

## For Consumers

### How do I know a signal is trustworthy?

1. **Check the `mr_enclave`** - This is a hash of the code that produced the signal
2. **Verify against audits** - Reputable providers publish their enclave code and audit reports
3. **Check on-chain verification** - The SSO-1 program verified the TEE attestation before storing

You're not trusting the provider - you're trusting the cryptographic attestation.

### What does `valid_until_slot` mean?

Signals expire based on Solana slots, not wall-clock time. A slot is ~400ms.

```
valid_until_slot = 250000000
current_slot     = 249999990
remaining        = 10 slots (~4 seconds)
```

If `current_slot > valid_until_slot`, the signal is expired and should not be used.

### Why slots instead of timestamps?

- Slots are verifiable on-chain without an oracle
- Timestamps require trusting an external time source
- Slot-based expiration aligns with Solana's consensus model

### Can I use expired signals?

No. The protocol enforces validity on submission, but you must check validity on read. Expired signals may reflect outdated market conditions.

### What if the signal is wrong?

SSO-1 verifies that a signal **came from a specific model** - it doesn't verify that the model is **accurate**. Model accuracy is the provider's responsibility. Check provider track records and audits before trusting their signals.

### How do I choose between multiple providers?

Consider:
- Audit status of their enclave
- Historical signal accuracy (if published)
- Confidence levels of their signals
- Signal types they offer
- Update frequency

---

## For Providers

### How do I keep my model secret?

Your model runs inside a TEE (AMD SEV-SNP). The host operator cannot:
- Read enclave memory
- Modify enclave execution
- Extract model weights

Only the `mr_enclave` (hash of your code) is public.

### What is `mr_enclave`?

`mr_enclave` is a SHA-256 hash of your enclave's code and initial state. It uniquely identifies your exact code version. When you update your model, the `mr_enclave` changes.

### Do I need to publish my source code?

No, but you should consider it for trust:

| Approach | Trust Level | Tradeoff |
|----------|-------------|----------|
| Closed source, no audit | Low | Maximum secrecy |
| Closed source, audited | Medium | Auditor verifies code matches mr_enclave |
| Open source | High | Anyone can verify, but logic is visible |

You can open-source the **infrastructure** while keeping **model weights** private.

### How do I update my model?

1. Build new container with updated model
2. Get new `mr_enclave` measurement
3. Add new enclave to your on-chain allowlist
4. Deploy new container
5. Remove old enclave after transition period

### What happens if my enclave is compromised?

1. Remove the compromised `mr_enclave` from your allowlist immediately
2. Deploy a patched container with new `mr_enclave`
3. Notify consumers to verify they're using the new enclave

Old signals signed by the compromised enclave will still exist on-chain but new signals cannot be submitted with the removed enclave.

### How much does it cost to run?

Costs include:
- Solana transaction fees (~0.000005 SOL per signal)
- Switchboard function execution fees
- RPC provider costs
- Container hosting (if not using Switchboard infra)

Exact costs depend on update frequency and infrastructure choices.

---

## Technical

### Why Anchor instead of native Solana?

Anchor provides:
- Automatic account serialization/deserialization
- Built-in security checks (signer, owner, PDA verification)
- IDL generation for client SDKs
- Cleaner instruction definitions

The protocol could be implemented in native Solana, but Anchor reduces boilerplate and common vulnerabilities.

### How large is a SignalAccount?

```
SignalAccount size: ~650 bytes

- Discriminator: 8 bytes
- Provider pubkey: 32 bytes
- Signal ID: 32 bytes
- MarketContext: ~100 bytes
- SignalAssessment: ~85 bytes
- TeeReceipt: ~250 bytes
- Metadata: ~50 bytes
- Reserved: ~100 bytes
```

Rent-exempt minimum: ~0.005 SOL per account.

### Can signals be updated or only created?

Both. Providers can:
- `submit_signal` - Create new signal
- `update_signal` - Update existing signal
- `revoke_signal` - Mark signal as revoked

Updates require a new TEE attestation.

### What's the maximum validity period?

Configured by the protocol admin. Default:
- Minimum: 10 slots (~4 seconds)
- Maximum: 1000 slots (~6.6 minutes)

Short validity periods ensure signals reflect current market conditions.

### How is the TEE attestation verified?

1. Switchboard V3 verifies the AMD SEV-SNP attestation off-chain
2. The attestation includes the `mr_enclave` measurement
3. On-chain, we verify `mr_enclave` is in the provider's allowlist
4. The enclave signature is verified against the enclave's public key

### Can I run this without Switchboard?

The protocol is designed for Switchboard V3, but the core verification logic is independent. You could:
1. Run your own TEE infrastructure
2. Submit attestations directly
3. Modify the verification logic for your setup

This requires significant additional work and is not recommended for most users.

---

## Security

### What attacks does SSO-1 prevent?

| Attack | Mitigation |
|--------|------------|
| Signal tampering | TEE attestation verification |
| Stale signal replay | Slot-relative validity, on-chain enforcement |
| Fake provider | Provider registry, enclave allowlist |
| Model extraction | TEE confidentiality |
| Front-running | Pull-based model (consumer initiates) |

### What attacks does SSO-1 NOT prevent?

| Attack | Why |
|--------|-----|
| Bad model | Protocol verifies provenance, not accuracy |
| Data source manipulation | Garbage in, garbage out |
| Provider collusion | Trust assumption on data sources |
| TEE hardware exploits | Relies on AMD security |

### Has SSO-1 been audited?

See [Security Policy](../blob/main/SECURITY.md) for current audit status.

### How do I report a vulnerability?

Email acephale4w@outlook.com/accursed.share@icloud.com or 4worlds.4w@gmail.com with:
- Description of the vulnerability
- Steps to reproduce
- Potential impact

Do not open public issues for security vulnerabilities.

---

## Troubleshooting

### "SignalExpired" error

The signal's `valid_until_slot` is in the past. Either:
- The provider needs to submit a new signal
- Your clock is out of sync (check `solana slot`)

### "EnclaveNotAllowed" error

The `mr_enclave` in the TEE receipt is not in the provider's allowlist. Either:
- Provider needs to add the enclave
- You're using an outdated enclave version
- The enclave was removed (possibly compromised)

### "InsufficientConfidence" error

Signal confidence is below the protocol minimum (default 50%). The provider's model isn't confident enough to publish this signal.

### "ProviderNotActive" error

The provider has been deactivated. Contact the provider or find an alternative.

### Signal account not found

The PDA derivation might be wrong. Verify:
- Correct program ID
- Correct provider pubkey
- Correct signal ID (32 bytes)

```typescript
const [signalPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("signal"), providerPubkey.toBuffer(), signalId],
  programId
);
```

---

## Roadmap

### What's planned for future versions?

- Intel TDX support
- Multi-asset signals
- Signal aggregation (multiple providers)
- Historical signal archives
- On-chain accuracy tracking

### How can I contribute?

See [Contributing](../blob/main/CONTRIBUTING.md) for guidelines. Key areas:
- Security review
- Client SDK improvements
- Documentation
- Testing

---

## Contact

- **GitHub Issues**: Bug reports, feature requests
- **Security**: security@[your-domain].com
- **General**: [your-contact-method]

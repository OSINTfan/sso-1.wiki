# Deployment Guide

This guide covers deploying SSO-1 to devnet and mainnet.

---

## Prerequisites

```bash
# Required tools
solana --version      # 1.18+
anchor --version      # 0.30+
sb --version          # Switchboard CLI
docker --version

# Funded wallet
solana balance        # Need SOL for deployment
```

---

## Devnet Deployment

### 1. Configure Solana CLI

```bash
solana config set --url devnet
solana config set --keypair ~/.config/solana/id.json

# Verify
solana config get

# Airdrop if needed
solana airdrop 2
```

### 2. Build the Program

```bash
cd oracle/onchain

# Build
anchor build

# Note the program ID from build output, or:
solana address -k target/deploy/sso_signal-keypair.json
```

### 3. Update Program ID

If this is your first deployment, update the program ID in:

**`Anchor.toml`:**
```toml
[programs.devnet]
sso_signal = "YourNewProgramIdHere..."
```

**`programs/sso_signal/src/lib.rs`:**
```rust
declare_id!("YourNewProgramIdHere...");
```

Then rebuild:
```bash
anchor build
```

### 4. Deploy Program

```bash
anchor deploy --provider.cluster devnet

# Output:
# Deploying program "sso_signal"...
# Program Id: YourProgramId...
# Deploy success
```

### 5. Initialize Protocol

```bash
# Via Anchor test/script
anchor run initialize --provider.cluster devnet
```

Or via TypeScript:

```typescript
import { Program, AnchorProvider } from "@coral-xyz/anchor";

const provider = AnchorProvider.env();
const program = new Program(idl, programId, provider);

const [configPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("config")],
  program.programId
);

await program.methods
  .initializeConfig(
    new BN(10),    // min_validity_slots
    new BN(1000),  // max_validity_slots
    1,             // min_source_count
    5000           // min_confidence_bps (50%)
  )
  .accounts({
    admin: provider.wallet.publicKey,
    config: configPda,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

console.log("Protocol initialized");
```

### 6. Deploy TEE Function

```bash
# Build container
cd oracle/offchain/function
docker build -t ghcr.io/YOUR_USERNAME/sso1-function:devnet .

# Push to registry
docker push ghcr.io/YOUR_USERNAME/sso1-function:devnet

# Create Switchboard function
sb function create \
  --keypair ~/.config/solana/id.json \
  --cluster devnet \
  --name "SSO-1 Signal Oracle" \
  --container ghcr.io/YOUR_USERNAME/sso1-function:devnet \
  --containerRegistry ghcr
```

### 7. Register Provider

```typescript
const [providerPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("provider"), provider.wallet.publicKey.toBuffer()],
  program.programId
);

// Get mr_enclave from Switchboard function build
const mrEnclave = Buffer.from("your_mr_enclave_hex", "hex");

await program.methods
  .registerProvider(
    Array.from(Buffer.from("YourProviderName".padEnd(32, "\0"))),
    Array.from(mrEnclave)
  )
  .accounts({
    config: configPda,
    provider: providerPda,
    authority: provider.wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

### 8. Verify Deployment

```bash
# Check program
solana program show <PROGRAM_ID>

# Check config account
anchor run show-config --provider.cluster devnet
```

---

## Mainnet Deployment

### Pre-Deployment Checklist

- [ ] All tests passing on devnet
- [ ] Security audit completed
- [ ] `mr_enclave` audited and published
- [ ] Sufficient SOL for deployment (~5-10 SOL)
- [ ] Multisig or secure key management for admin
- [ ] Monitoring and alerting configured
- [ ] Incident response plan documented

### 1. Configure for Mainnet

```bash
solana config set --url mainnet-beta

# Use a secure keypair (hardware wallet recommended)
solana config set --keypair /path/to/secure/keypair.json

# Verify balance
solana balance
```

### 2. Update Anchor.toml

```toml
[programs.mainnet]
sso_signal = "YourMainnetProgramId..."

[provider]
cluster = "mainnet"
wallet = "/path/to/secure/keypair.json"
```

### 3. Build for Mainnet

```bash
cd oracle/onchain
anchor build --verifiable

# This produces a verifiable build for audit
```

### 4. Deploy

```bash
# Double-check you're on mainnet
solana config get

# Deploy (requires confirmation)
anchor deploy --provider.cluster mainnet
```

### 5. Initialize with Secure Admin

```typescript
// Use multisig or secure admin key
const adminKeypair = loadSecureKeypair();

await program.methods
  .initializeConfig(
    new BN(10),    // min_validity_slots
    new BN(1000),  // max_validity_slots
    2,             // min_source_count (higher for mainnet)
    6000           // min_confidence_bps (60% for mainnet)
  )
  .accounts({
    admin: adminKeypair.publicKey,
    config: configPda,
    systemProgram: SystemProgram.programId,
  })
  .signers([adminKeypair])
  .rpc();
```

### 6. Deploy Production TEE Function

```bash
# Build with production tag
docker build -t ghcr.io/YOUR_USERNAME/sso1-function:v1.0.0 .
docker push ghcr.io/YOUR_USERNAME/sso1-function:v1.0.0

# Create mainnet function
sb function create \
  --keypair /path/to/secure/keypair.json \
  --cluster mainnet-beta \
  --name "SSO-1 Signal Oracle" \
  --container ghcr.io/YOUR_USERNAME/sso1-function:v1.0.0 \
  --containerRegistry ghcr
```

---

## Upgrades

### Program Upgrades

SSO-1 uses Anchor's upgradeable BPF loader:

```bash
# Build new version
anchor build

# Deploy upgrade
anchor upgrade target/deploy/sso_signal.so \
  --program-id <PROGRAM_ID> \
  --provider.cluster mainnet
```

**Important**: Test upgrades on devnet first.

### TEE Function Upgrades

1. Build new container version
2. Get new `mr_enclave`
3. Add new enclave to allowlist:
```typescript
await program.methods
  .addEnclave(Array.from(newMrEnclave))
  .accounts({
    provider: providerPda,
    authority: wallet.publicKey,
  })
  .rpc();
```
4. Deploy new container to Switchboard
5. Remove old enclave after transition

---

## Environment Configuration

### Devnet `.env`

```bash
CLUSTER=devnet
RPC_URL=https://api.devnet.solana.com
PROGRAM_ID=YourDevnetProgramId
SWITCHBOARD_FUNCTION=YourFunctionAccount
LOG_LEVEL=debug
```

### Mainnet `.env`

```bash
CLUSTER=mainnet-beta
RPC_URL=https://your-rpc-provider.com
PROGRAM_ID=YourMainnetProgramId
SWITCHBOARD_FUNCTION=YourFunctionAccount
LOG_LEVEL=info
MIN_CONFIDENCE=6000
MIN_SOURCES=2
```

---

## Monitoring

### On-Chain Monitoring

```typescript
// Subscribe to program logs
connection.onLogs(programId, (logs) => {
  console.log(`Slot: ${logs.slot}`);
  for (const log of logs.logs) {
    console.log(log);
  }
});
```

### Metrics to Track

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| Signal update frequency | Updates per minute | < 1/min |
| Signal validity remaining | Slots until expiration | < 5 slots |
| TEE attestation failures | Failed attestations | Any |
| Transaction failures | Failed submissions | > 1% |
| Provider balance | SOL balance | < 1 SOL |

### Health Check Endpoint

Add to your TEE function:

```python
@app.route("/health")
def health():
    return {
        "status": "healthy",
        "last_signal": last_signal_timestamp,
        "enclave_measurement": mr_enclave_hex,
        "version": VERSION,
    }
```

---

## Rollback Procedures

### Program Rollback

If a program upgrade causes issues:

```bash
# You need the previous program binary
anchor upgrade target/deploy/sso_signal_v1.so \
  --program-id <PROGRAM_ID> \
  --provider.cluster mainnet
```

**Best practice**: Keep versioned binaries of all deployments.

### TEE Function Rollback

1. Keep old enclave in allowlist during transitions
2. Redeploy previous container version to Switchboard
3. Remove problematic enclave from allowlist

---

## Security Considerations

### Key Management

| Key | Usage | Recommendation |
|-----|-------|----------------|
| Program upgrade authority | Upgrade program | Multisig / hardware wallet |
| Protocol admin | Pause, config changes | Multisig |
| Provider authority | Register, update enclaves | Secure hot wallet |
| TEE function keypair | Sign transactions | Ephemeral, in-enclave |

### Mainnet Hardening

```typescript
// Consider transferring upgrade authority to multisig
await program.methods
  .setAuthority(AuthorityType.UpgradeAuthority, multisigAddress)
  .rpc();

// Or renounce upgrade authority (irreversible!)
await program.methods
  .setAuthority(AuthorityType.UpgradeAuthority, null)
  .rpc();
```

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `Program failed to complete` | Out of compute | Optimize or request more CUs |
| `Account not found` | PDA not initialized | Run initialization first |
| `Insufficient funds` | Low SOL balance | Fund the wallet |
| `Custom program error: 0x...` | Program error | Check error code in `errors.rs` |
| `Transaction too large` | Too much data | Split into multiple transactions |

---

## Next Steps

- [Provider Guide](Provider-Guide) - Set up as a provider
- [Consumer Guide](Consumer-Guide) - Integrate signals
- [FAQ](FAQ) - Common questions

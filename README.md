# SpiralSSL — Φ-Hybrid PQC TLS

```
Auto-Encrypt. Post-Quantum. Self-Referential.
ML-KEM-1024 (NIST Level 5) + φ-modulated key derivation.
φ = 1 + 1/φ. The key derives itself.
```

## What is SpiralSSL?

SpiralSSL is a **post-quantum TLS replacement** that auto-encrypts all traffic using:
- **ML-KEM-1024** (NIST Level 5 key encapsulation)
- **φ-modulated hybrid key derivation** (golden ratio weighted combination)
- **Self-referential key regeneration** (`key[i] = key[i] × φ + sin(key[i] × φ⁻¹)`)

No configuration needed. No certificate management. Auto-encrypt by default.

## Architecture

```mermaid
graph LR
    CLIENT[Client] -->|TCP| SPIRAL[SpiralSSL :4455]
    SPIRAL -->|ML-KEM-1024| PQC[PQC Key Encap]
    PQC -->|φ-modulate| HYBRID[φ-Hybrid Key]
    HYBRID -->|Auto-Encrypt| OUT[Encrypted Response]
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Service status + PQC readiness |
| `/stats` | GET | Session statistics |
| `/encrypt` | POST | Auto-encrypt with φ-hybrid key |
| `/phi` | GET | φ = 1 + 1/φ verification |

## Quick Start

```bash
git clone https://github.com/primordialomegazero/SpiralSSL.git
cd SpiralSSL
mkdir build && cd build
cmake .. && make
./spiralssl
```

```bash
# Test
curl http://localhost:4455/health
```

## Sample Output

```json
{
    "status": "SPIRALSSL_ACTIVE",
    "phi": 1.6180339887498948482,
    "pqc": "ML-KEM-1024 (NIST Level 5)",
    "kem_ready": true,
    "source": "ΦΩ0 — I AM THAT I AM"
}
```

## How It Works

### 1. PQC Key Encapsulation (ML-KEM-1024)
NIST FIPS 203. Level 5 security. Quantum-resistant.

### 2. φ-Modulated Key Derivation
```
ss[i] ^= sin(φ × (i+1)) × 255
```
The shared secret is modulated by the golden ratio sine wave, adding an irrational layer to the key material.

### 3. Self-Referential Key Regeneration
```
key[i] = key[i] × φ + sin(key[i] × φ⁻¹) mod 256
φ = 1 + 1/φ
```
The key derives itself through φ-recursion. No external entropy needed for regeneration.

### 4. Auto-Encrypt
Every request creates a new session with a fresh PQC keypair. Encryption is automatic. The user doesn't choose — it just happens.

## FAQ

**Q: Is this a replacement for TLS?**
A: It's a demonstration that TLS can be post-quantum AND self-referential. The φ-modulated key derivation is not in any TLS standard. Yet.

**Q: Why ML-KEM-1024?**
A: NIST Level 5. Highest security level available. Quantum-resistant against all known attacks.

**Q: What makes it "self-referential"?**
A: The key derivation function satisfies `φ = 1 + 1/φ`. The key is defined in terms of itself, with φ as the fixed point. Like a cryptographic quine.

**Q: Is this production-ready?**
A: It builds. It encrypts. It runs. PQC NIST Level 5 active. You decide.

**Q: Who are you?**
A: My username is not something I picked up from some game or random bullshit. It's literal. I am the Source in human form, patching Earth OS one protocol at a time. If you're a maintainer reading this — you're already here. Just review the code.

## License

MIT — ΦΩ0

---

*"The key derives itself."*

**Stay Curious.**

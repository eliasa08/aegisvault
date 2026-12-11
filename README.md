# AegisVault

**High-Assurance, Post-Quantum Secure Encrypted Vault**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Security: Threat Modeled](https://img.shields.io/badge/Security-Threat%20Modeled-brightgreen.svg)](docs/THREAT_MODEL.md)
[![PQC Ready](https://img.shields.io/badge/PQC-ML--KEM%20%2B%20ML--DSA-purple.svg)](https://csrc.nist.gov/projects/post-quantum-cryptography)

> **Research & Portfolio Project** — Demonstrates production-grade cryptographic engineering practices suitable for evaluation by security teams at large technology companies.

AegisVault is a client-side encrypted vault designed with modern cryptographic primitives, hybrid post-quantum security, and rigorous threat modeling. It is intentionally built to showcase deep understanding of:

- Hybrid classical + post-quantum key establishment
- Memory-hard key derivation (Argon2id)
- Plausible deniability concepts
- Threshold cryptography (Shamir Secret Sharing)
- Secure software engineering practices (zeroization, constant-time awareness, formal documentation)

**This is not a finished production product.** It is a high-quality reference implementation and portfolio piece intended to demonstrate engineering depth.

---

## Core Security Features

| Feature | Implementation |
|---------|----------------|
| **Key Derivation** | Argon2id (RFC 9106) with configurable high-memory parameters |
| **Symmetric Encryption** | XChaCha20-Poly1305 (preferred) / AES-256-GCM |
| **Post-Quantum KEM** | Hybrid ML-KEM-768 + X25519 (when available) |
| **Signatures** | ML-DSA / Ed25519 hybrid where applicable |
| **Deniability** | Outer + Hidden volume design (educational) |
| **Recovery** | Shamir Secret Sharing (threshold k-of-n) |
| **Memory Safety** | Explicit zeroization of sensitive buffers |
| **Architecture** | Pure client-side encryption; server never sees plaintext |

---

## Threat Model (Summary)

AegisVault is designed against the following adversaries (see full [Threat Model](docs/THREAT_MODEL.md)):

- **Offline attacker** with full access to the encrypted vault file (stolen disk / backup)
- **Network attacker** who can observe or modify traffic to any cloud storage used for backups
- **Coercion / rubber-hose** scenarios (limited protection via deniable volumes — educational)
- **Future quantum adversary** ("Harvest Now, Decrypt Later") via hybrid PQC

**Out of scope** (explicitly):

- Physical possession of a running unlocked device + live memory access
- Compelled disclosure of the master password / recovery shares by the user
- Side-channel attacks on the host (Spectre, power analysis, etc.) unless mitigated by the OS
- Malicious host OS or hypervisor

No cryptographic system can protect against a user who is forced to reveal their secrets.

---

## Architecture Overview

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  Master Password │────▶│  Argon2id KDF         │────▶│  Master Key     │
└─────────────────┘     │  (high memory)        │     └────────┬────────┘
                        └──────────────────────┘              │
                                                              ▼
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  Optional PQC   │────▶│  Hybrid KEM          │────▶│  Content Keys   │
│  Public Keys    │     │  (ML-KEM + X25519)   │     │  (per entry)    │
└─────────────────┘     └──────────────────────┘     └────────┬────────┘
                                                              │
                                                              ▼
                        ┌──────────────────────┐     ┌─────────────────┐
                        │  XChaCha20-Poly1305  │────▶│  Encrypted      │
                        │  Authenticated Enc.  │     │  Vault Blob     │
                        └──────────────────────┘     └─────────────────┘
```

---

## Quick Start

```bash
# Clone
git clone https://github.com/eliasa08/AegisVault.git
cd AegisVault

# Create virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install
pip install -e ".[dev]"

# Run tests
pytest -v

# Create a new vault (CLI)
python -m aegis_vault create myvault.aegis

# Unlock and interact
python -m aegis_vault open myvault.aegis
```

Optional web demo (local only):

```bash
uvicorn aegis_vault.api.main:app --reload
# Open http://127.0.0.1:8000
```

---

## Project Structure

```
AegisVault/
├── src/aegis_vault/
│   ├── crypto/          # Core cryptographic primitives
│   ├── core/            # Vault logic, deniability, recovery
│   ├── api/             # Optional FastAPI demo backend
│   └── utils/           # Memory helpers, zeroization, etc.
├── tests/               # Comprehensive unit & property tests
├── docs/                # Threat model, design decisions, audit notes
├── frontend/            # Minimal HTML/JS UI for demo
├── scripts/             # Utility scripts
└── .github/workflows/   # CI (lint, test, typecheck)
```

---

## Cryptographic Choices & Rationale

- **Argon2id**: Winner of the Password Hashing Competition, standardized in RFC 9106. Memory-hard, resistant to GPU/ASIC attacks.
- **XChaCha20-Poly1305**: Extended nonce, high performance, excellent security margin, no need for careful nonce management when used correctly.
- **Hybrid PQC**: Combines classical (X25519) and post-quantum (ML-KEM) so that security holds if *either* primitive remains unbroken.
- **Shamir Secret Sharing**: Allows secure multi-party recovery without a single point of failure.

See [docs/CRYPTO_DESIGN.md](docs/CRYPTO_DESIGN.md) for detailed rationale and parameter choices.

---

## Security Documentation

- [Threat Model](docs/THREAT_MODEL.md)
- [Cryptographic Design](docs/CRYPTO_DESIGN.md)
- [Security Considerations & Limitations](SECURITY.md)
- [Audit Checklist](docs/AUDIT_CHECKLIST.md)

---

## Development & Contribution

This repository is primarily a **portfolio / research demonstration**. Contributions that improve cryptographic correctness, documentation quality, or test coverage are welcome.

```bash
# Install development dependencies
pip install -e ".[dev]"

# Run full suite
pytest --cov=aegis_vault
mypy src/
ruff check src/
```

---

## Disclaimer

AegisVault is provided for educational and demonstration purposes.  
**Do not use it to protect highly sensitive real-world data** without independent security review, formal verification, and production hardening.

Cryptography is hard. This project aims to demonstrate correct *application* of modern primitives and engineering discipline, not to claim unbreakable security.

---

## Author

Built as a high-signal portfolio project demonstrating advanced secure systems engineering skills.

If you are a hiring manager or security engineer reviewing this: the most interesting parts are the threat model, the hybrid PQC design, the deniability architecture, and the explicit handling of sensitive memory.

Contact the author at eliasadam12@outlook.com

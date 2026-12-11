# Security Policy & Considerations

## Reporting Vulnerabilities

This is a portfolio / research project. If you discover a security issue in the design or implementation, please open a GitHub issue with the label `security` or contact the author privately.

## Known Limitations (Intentional Transparency)

1. **Python Memory Model**  
   Sensitive data (keys, passwords) cannot be reliably zeroed in all cases due to garbage collection, string interning, and object representation. The code uses `bytearray` + explicit zeroing where possible and documents the residual risk.

2. **Deniable Volumes**  
   The hidden volume feature is educational. Real-world deniable encryption is extremely difficult to get right (file size oracles, access pattern analysis, multi-snapshot forensics, etc.). Do not rely on it for real coercion resistance without extensive further work.

3. **No Formal Verification**  
   The cryptographic code has not been formally verified or independently audited. It is intended to demonstrate correct *usage* of modern primitives and clean engineering.

4. **Shamir Implementation**  
   The included Shamir Secret Sharing uses GF(2^8) for clarity. For production high-value secrets, prefer a well-reviewed implementation over a larger field or with constant-time guarantees.

5. **Dependency Trust**  
   Security rests on `cryptography`, `PyNaCl`, and `argon2-cffi`. Keep them updated.

## Recommended Practices When Evaluating or Extending

- Treat the master password as the root of trust.
- Prefer hardware-backed key storage (TPM, Secure Enclave, YubiKey) for real deployments.
- Run the vault process with minimal privileges.
- Consider memory locking (`mlock`) and process isolation.
- Perform independent code review and, ideally, a professional audit before any production use.

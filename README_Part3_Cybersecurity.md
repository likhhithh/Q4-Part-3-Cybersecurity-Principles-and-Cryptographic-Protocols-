# README — Part 3: Cybersecurity Principles and Cryptographic Protocols

All answers are in `cybersecurity_answers.md`. This README summarises the key design decisions and analysis.

---

## CIA Triad Summary (Task 3.1)

The scenario involves four events, each violating a distinct CIA property:
- Plain HTTP login → **Confidentiality** violated (passive eavesdropping)
- Credential capture → **Confidentiality** violated (passive attack)
- Session token replay → **Confidentiality + Integrity** violated (replay / session hijacking)
- Marks record modification → **Integrity** violated (active data tampering)

The credential-capture is classified as a **passive attack** because the attacker only observes traffic without injecting or altering any packets.

---

## Authentication Design Decisions (Task 3.2)

**2FA choice: TOTP (Time-based One-Time Password)**
Selected as the possession-based second factor because it requires physical access to the student's registered device at the moment of login. It requires no additional hardware beyond a smartphone and is widely supported. An attacker with only the stolen password cannot authenticate.

**Integrity primitive choice: SHA-256 hashing**
Hashing is chosen over encryption because integrity checking does not require reversibility. Symmetric encryption is reversible and requires key management; asymmetric encryption is too slow for per-record checks. SHA-256 produces a deterministic fixed-length digest — any change to the record produces a completely different hash.

**Non-repudiation requires asymmetric cryptography** because a private key is known only to the signer. A hash alone proves the data is unchanged but cannot prove who produced it — any party with the hash function can compute the same value.

---

## RSA Key Generation Summary (Task 3.3)

```
p = 5, q = 11
n = 55, φ(n) = 40
e = 3, d = 27
Public key:  (3, 55)
Private key: (27, 55)
Encrypt m=3: c = 3^3 mod 55 = 27
Decrypt c=27: m = 27^27 mod 55 = 3 ✓
```

---

## Diffie-Hellman Summary (Task 3.4)

```
p = 23, g = 5
Alice: a=6, A = 5^6 mod 23 = 8
Bob:   b=15, B = 5^15 mod 23 = 19
Shared K = 19^6 mod 23 = 8^15 mod 23 = 2 ✓
```

Without authentication, DH is vulnerable to a **Man-in-the-Middle attack** — the attacker establishes independent shared secrets with both parties and decrypts all traffic undetected.

---

## TLS and Hardening Decisions (Task 3.5)

**TLS 1.3 over TLS 1.2:**
- 1 round-trip vs 2 — reduces latency for students on mobile networks.
- Forward secrecy mandatory — past sessions cannot be decrypted even if the server's private key is later compromised.

**OS Hardening priorities for a new Linux server:**
1. Patch immediately (`apt upgrade`)
2. Disable unused services
3. Disable root SSH login
4. Configure host-based firewall (ufw)

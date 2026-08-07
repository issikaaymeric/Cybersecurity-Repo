# Cryptography for Dummies — TryHackMe

**Category:** Cryptography Fundamentals | **Difficulty:** Easy | **Type:** Walkthrough Room

---

## 1. Executive Summary

An introductory room covering classical and modern cryptographic concepts: encoding vs. encryption, symmetric vs. asymmetric ciphers, hashing, and practical decoding of Caesar/Vigenère-style ciphertext challenges. No live target — the "findings" are conceptual weaknesses of classical cryptosystems illustrated through solved exercises.

## 2. Scope & Methodology
- Terminology: encoding, encryption, hashing (one-way vs. reversible)
- Classical ciphers: Caesar, Vigenère, substitution
- Modern primitives overview: AES (symmetric), RSA (asymmetric), SHA-family (hashing)
- Practical decoding exercises

## 3. Technical Walkthrough

### Encoding vs Encryption
Base64/Hex are encodings (no key, trivially reversible), not encryption:
```bash
echo "SGVsbG8=" | base64 -d
```

### Caesar Cipher
Brute-forced with a fixed shift range (26 possibilities):
```python
def caesar_decrypt(ct, shift):
    return ''.join(
        chr((ord(c) - 65 - shift) % 26 + 65) if c.isupper() else c
        for c in ct
    )

for s in range(26):
    print(s, caesar_decrypt("KHOOR", s))
```
Or via `CyberChef`'s "ROT13 Brute Force" recipe for interactive solving.

### Vigenère Cipher
Requires a keyword; solved either with a known/guessed key or frequency-analysis-assisted key-length detection (Kasiski examination), then per-column Caesar decryption.

### Hash Identification & Cracking
```bash
hashid <hash>
hashcat -m 0 hash.txt rockyou.txt   # mode 0 = MD5
```

### RSA Basics
Given small `n`, `e`, factor `n` into `p`,`q` to derive the private exponent `d`:
```python
from sympy import factorint
n = 3233
factors = factorint(n)  # {p: 1, q: 1}
```

## 4. Findings (illustrative, classical ciphers)

| # | Weakness | Severity | Note |
|---|---|---|---|
| F1 | Fixed-shift ciphers (Caesar) | Critical | 26-key exhaustive brute force |
| F2 | Short/reused Vigenère keys | High | Vulnerable to frequency/Kasiski analysis |
| F3 | Small RSA modulus | Critical | Trivially factorable with modern tooling |
| F4 | Unsalted fast hashes (MD5/SHA1 for passwords) | High | GPU-crackable at high speed |

## 5. Remediation (applied to real systems)
1. Never use classical ciphers for confidentiality — use vetted modern primitives (AES-256-GCM, ChaCha20-Poly1305).
2. Use RSA key sizes ≥ 2048 bits (3072+ recommended going forward).
3. Store passwords with slow, salted KDFs (bcrypt, scrypt, Argon2) — never raw MD5/SHA1.

## 6. Skills Demonstrated
Cipher identification and manual/tool-assisted decryption, hash identification and cracking with `hashcat`, basic RSA math, CyberChef workflow proficiency.

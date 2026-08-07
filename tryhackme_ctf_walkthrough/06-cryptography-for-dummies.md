# Cryptography for Dummies — Walkthrough

**Difficulty:** Easy | **Category:** Cryptography Fundamentals

## Encoding vs Encryption
Base64/Hex are encodings — no key, trivially reversible:
```bash
echo "SGVsbG8=" | base64 -d
```

## Caesar Cipher
Brute-force all 26 shifts:
```python
def caesar_decrypt(ct, shift):
    return ''.join(
        chr((ord(c) - 65 - shift) % 26 + 65) if c.isupper() else c
        for c in ct
    )

for s in range(26):
    print(s, caesar_decrypt("KHOOR", s))
```
Or use CyberChef's "ROT13 Brute Force" recipe.

## Vigenère Cipher
Solve with a known/guessed keyword, or via Kasiski examination to detect key length, then per-column Caesar decryption.

## Hash Identification & Cracking
```bash
hashid <hash>
hashcat -m 0 hash.txt rockyou.txt   # mode 0 = MD5
```

## RSA Basics
Given a small modulus `n`, factor to recover `p`, `q`, then derive the private exponent:
```python
from sympy import factorint
n = 3233
factors = factorint(n)
```

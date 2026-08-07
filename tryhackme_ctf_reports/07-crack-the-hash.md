# Crack the Hash — TryHackMe

**Category:** Password Cracking | **Difficulty:** Easy | **Type:** CTF Challenge

---

## 1. Executive Summary

A pure password-cracking exercise: a set of hashes of varying algorithms (MD5, SHA1, SHA256, NTLM, bcrypt, etc.) must be identified and cracked using dictionary and mask attacks. Demonstrates the practical impact of weak hashing choices and weak/common passwords.

## 2. Scope & Methodology
- Hash algorithm identification
- Dictionary attacks (`rockyou.txt`)
- Mask/brute-force attacks for structured passwords
- Tooling: `hashid`, `hashcat`, `john`

## 3. Technical Walkthrough

### Identification
```bash
hashid '<hash>'
# or
hash-identifier
```
Length and format (hex length, `$` delimiters for salted formats) narrow down the algorithm — e.g. 32 hex chars → MD5, 40 → SHA1, 64 → SHA256, `$2a$`/`$2b$` → bcrypt.

### Dictionary Cracking
```bash
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt      # MD5
hashcat -m 100 -a 0 hash.txt /usr/share/wordlists/rockyou.txt    # SHA1
hashcat -m 1400 -a 0 hash.txt /usr/share/wordlists/rockyou.txt   # SHA256
```
Equivalent with `john`:
```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
```

### Salted / Slow Hashes
```bash
hashcat -m 3200 -a 0 hash.txt /usr/share/wordlists/rockyou.txt   # bcrypt
```
Bcrypt's deliberate slowness means only small wordlists/known-candidate passwords are feasible in a reasonable timeframe — a design property, not a limitation of the tooling.

### Mask Attacks (structured passwords, e.g. known pattern like `word####`)
```bash
hashcat -m 0 -a 3 hash.txt ?l?l?l?l?l?d?d?d?d
```

## 4. Findings

| # | Finding | Severity | Note |
|---|---|---|---|
| F1 | Fast, unsalted hashing algorithms (MD5/SHA1) in use | High | GPU-crackable at billions of guesses/sec |
| F2 | Dictionary-crackable passwords present in dataset | High | Confirms weak password hygiene |
| F3 | Predictable password structure (mask-attackable) | Medium | Reduces effective keyspace drastically |

## 5. Remediation
1. Use Argon2id/bcrypt/scrypt for all credential storage — never general-purpose fast hashes.
2. Enforce password complexity and check against breach-corpus denylists (e.g. HaveIBeenPwned API) at registration/change time.
3. Add per-user salting (standard in bcrypt/Argon2 by design) to defeat precomputed rainbow tables.

## 6. Skills Demonstrated
Hash format identification, `hashcat`/`john` mode selection, dictionary vs. mask attack strategy selection.

# Crack the Hash — Walkthrough

**Difficulty:** Easy | **Category:** Password Cracking

## Identification
```bash
hashid '<hash>'
# or
hash-identifier
```
Length/format narrows the algorithm — 32 hex chars → MD5, 40 → SHA1, 64 → SHA256, `$2a$`/`$2b$` → bcrypt.

## Dictionary Cracking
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

## Salted / Slow Hashes
```bash
hashcat -m 3200 -a 0 hash.txt /usr/share/wordlists/rockyou.txt   # bcrypt
```

## Mask Attacks (known password structure)
```bash
hashcat -m 0 -a 3 hash.txt ?l?l?l?l?l?d?d?d?d
```

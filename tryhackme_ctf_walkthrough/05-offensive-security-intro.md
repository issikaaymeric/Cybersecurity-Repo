# Offensive Security Intro — Walkthrough

**Difficulty:** Easy | **Category:** Introductory Ethical Hacking

## Passive vs Active Recon
```bash
whois example.thm
nslookup example.thm
```
Passive recon (OSINT, DNS, WHOIS) never touches the target directly; active recon (`nmap`, `ping`) does.

## Scanning
```bash
nmap -sV -sC <TARGET_IP>
```
Identify open ports/services, then map banner-grabbed versions to known CVEs:
```bash
searchsploit <service> <version>
```

## Exploitation
The room's target runs a known-vulnerable service version. Match the version string to a public exploit and run it against the lab target in a controlled manner (exact steps depend on the specific service deployed — this room is intentionally guided, follow the in-room prompts for the exact binary/exploit pairing).

## Reporting
Document scope, methodology, findings (with severity), and remediation as you go — this is the habit the room is designed to instill, and the structure carried through the rest of these writeups.

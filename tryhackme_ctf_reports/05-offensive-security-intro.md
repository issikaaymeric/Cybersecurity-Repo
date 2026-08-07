# Offensive Security Intro — TryHackMe

**Category:** Introductory Ethical Hacking | **Difficulty:** Easy | **Type:** Walkthrough Room

---

## 1. Executive Summary

This room is a guided introduction to offensive security fundamentals rather than an open-ended box, walking through the phases of an engagement (recon → scanning → exploitation → reporting) against a small deliberately vulnerable target, and introducing legal/ethical framing for authorized testing.

**Overall risk: N/A (training room)** — findings below reflect concepts demonstrated, not a standalone target assessment.

## 2. Scope & Methodology
- Reconnaissance concepts: passive vs. active
- Scanning fundamentals with `nmap`
- Basic exploitation of a known vulnerable service
- Introductory reporting structure

## 3. Technical Walkthrough

### Passive/Active Recon
Distinguishing OSINT-style passive recon (WHOIS, DNS, public records) from active recon that touches the target (`nmap`, `ping`).
```bash
whois example.thm
nslookup example.thm
```

### Scanning
```bash
nmap -sV -sC <TARGET_IP>
```
Identifying open ports/services and mapping them to known CVEs via `searchsploit` or the NVD.

### Exploitation
The room's target runs an outdated, known-vulnerable service (illustrative — version dependent on the specific deployment). Concept demonstrated: matching a banner-grabbed version string to a public exploit and executing it in a controlled lab.
```bash
searchsploit <service> <version>
```

### Reporting
Introduces the standard structure used throughout this document set: scope, methodology, findings with severity, and remediation — establishing the habit of writing findings as you go rather than reconstructing them afterward.

## 4. Findings (illustrative)

| # | Concept | Severity | Note |
|---|---|---|---|
| F1 | Outdated service version exposed | High | Demonstrates version-fingerprinting risk |
| F2 | Lack of documented authorization scope in ad-hoc testing | Process | Reinforces need for signed ROE before real engagements |

## 5. Remediation
1. Patch management cadence to eliminate known-CVE service versions.
2. Formalize scope/rules-of-engagement documentation before any real-world assessment.

## 6. Skills Demonstrated
Recon/scanning/exploitation phase structure, `nmap` fundamentals, exploit-database research workflow, professional reporting habits.

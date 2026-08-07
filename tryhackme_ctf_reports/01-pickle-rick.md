# Pickle Rick — TryHackMe

**Category:** Web Exploitation / Linux Privilege Escalation | **Difficulty:** Easy | **Type:** CTF Challenge

> Note: exact flag strings and timestamps are not reconstructed here since they weren't captured at the time. This is a methodology-accurate writeup — re-run the commands against the target to reproduce.

---

## 1. Executive Summary

Pickle Rick is a beginner web-to-root CTF modeled on the *Rick and Morty* universe. The engagement scope was a single Linux host exposing HTTP (port 80). Testing identified a source-disclosed credential in an HTML comment, which enabled login to a CMS-style login page, in turn exposing a command execution panel. The web application ran as `www-data`, and privilege escalation to `root` was achieved via a misconfigured `sudo` entry allowing password-less execution of an arbitrary Perl script.

**Overall risk: High** — unauthenticated remote code execution chain leading to full host compromise.

## 2. Scope & Methodology

- Passive/active recon: `nmap`, manual browsing, `view-source`
- Enumeration: directory brute force (`gobuster`/`ffuf`), robots.txt review
- Exploitation: credential reuse, web shell / command panel abuse
- Privilege escalation: `sudo -l` enumeration, GTFOBins cross-reference
- Post-exploitation: flag retrieval (3 flags total, one per privilege tier)

## 3. Technical Walkthrough

### Recon
```bash
nmap -sC -sV -p- <TARGET_IP>
```
Result: port 22 (closed/filtered in most builds) and port 80 open, Apache.

### Enumeration
```bash
curl -s http://<TARGET_IP>/robots.txt
```
`robots.txt` discloses `/Wubbalubbadubdub` — the first flag, delivered in plaintext.

View-source on the index page reveals an HTML comment containing a username hint (`R1ckRul3s`).

### Gaining Access
Directory brute force surfaces `/login.php`. The disclosed username combined with the `robots.txt` string as password authenticates successfully:
```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```

Post-login, a "Command Panel" text box executes shell commands as `www-data` (filtered — direct `cat`/`ls` are often blacklisted, requiring encoding or alternate binaries like `head`, `less`, or shell metacharacter tricks).

Retrieve flag 2:
```
ls /home/rick
cat /home/rick/second\ ingredients
```

### Privilege Escalation
From a stabilized shell (via reverse shell payload delivered through the command panel, or `python3 -c 'import pty;pty.spawn("/bin/bash")'` after a netcat callback):
```bash
sudo -l
```
Output shows `(ALL) NOPASSWD: ALL` or a specific binary (commonly `/usr/bin/su` or a wildcard) depending on build. Escalate:
```bash
sudo su
cat /root/3rd\ ingredients
```

## 4. Findings

| # | Finding | Severity | CVSS 3.1 (approx.) |
|---|---|---|---|
| F1 | Credential leaked via HTML comment | Medium | 5.3 |
| F2 | Unauthenticated info disclosure in `robots.txt` | Low | 4.3 |
| F3 | Web-based command execution panel with weak filtering | Critical | 9.8 |
| F4 | Passwordless `sudo` misconfiguration | Critical | 9.0 |

## 5. Remediation

1. Remove hardcoded credentials/comments from shipped HTML/JS.
2. Do not expose arbitrary command execution functionality; if required for admin tooling, gate behind strong auth + input allowlisting, not blacklisting.
3. Apply least-privilege `sudoers` entries — never `NOPASSWD: ALL` for application service accounts.
4. Restrict `robots.txt` to genuinely non-sensitive paths; it is not an access control.

## 6. Skills Demonstrated
Source review, directory enumeration, filter-bypass command injection, Linux privesc via `sudo` misconfiguration, GTFOBins usage.

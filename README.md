# Home Network Security Assessment
 
A hands-on reconnaissance and vulnerability assessment of my own home network — router, Windows workstation, and connected mobile devices — performed with Kali Linux, PentAGI, `arp-scan`, `nmap`, and custom Python PoC scripts.
 
📄 **[Read the full report →](./home-network-security-assessment.md)**
 
## Why I did this
 
Wanted to practice an end-to-end internal network pentest workflow — discovery, enumeration, vulnerability assessment, controlled exploitation, and remediation reporting — against infrastructure I own and control.
 
## What I found
 
| Asset | Result |
|---|---|
| Router (Tozed Kangwei ZLT W154R PLUS) | 🔴 **Unauthenticated JSON-RPC API** leaks IMSI, IMEI, ICCID, and active session tokens |
| Windows workstation | 🟢 Hardened — SMB signing enforced, anonymous enumeration blocked |
| Mobile devices (iOS/Android) | 🟢 Minimal attack surface, no exposed vulnerable services |
 
The headline issue: the router's `/cgi-bin/http.cgi` endpoint accepts an empty `sessionId` for several read-only commands, letting anyone on the local network pull sensitive cellular telemetry and session tokens without logging in — while admin actions (reboot, config changes) correctly stay locked down.
 
## Methodology
 
1. **Discovery** — ARP sweep to find live hosts
2. **Identification** — hostname resolution + `nmap -sV -sC` service fingerprinting
3. **Vulnerability assessment** — header/TLS review, firmware analysis, web app fuzzing, API probing
4. **Exploitation (PoC)** — scripted, read-only proof that the disclosure is real
5. **Reporting** — prioritized remediation roadmap
 
See the [full report](./home-network-security-assessment.md) for the complete device inventory, findings, PoC code, and fix recommendations.
 
## Scope & ethics
 
All testing was performed against **infrastructure I own**, on **my own network**, with no third-party systems touched. Exploitation was limited to non-destructive, read-only data-disclosure checks — no configuration changes, reboots, or credential attacks were attempted.
 
## Repo structure
 
```
.
├── README.md                              ← you are here
└── home-network-security-assessment.md    ← full technical report
```
 
## Status
 
✅ Assessment complete. Remediation (router firmware/API hardening) is the next step.
 

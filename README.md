# Home Network Security Assessment
 
A hands-on reconnaissance and vulnerability assessment of my own home network ( router, Windows workstation, and connected mobile devices ) performed with Kali Linux, PentAGI.
 
📄 **[Read the full report →](./home-network-security-assessment.md)**
 
## Why I did this
 
An assignment given to me by my teacher to practice an internal network pentest workflow against my home network and devices connected

Project Requirements:

1. Ensure that at least 3–4 devices are connected to your personal router.
2. Use Kali Linux and PentAGI to discover the devices connected to your network.
3. Identify the devices, their IP addresses, MAC addresses, hostnames, and exposed services where possible.
4. Investigate your router for security weaknesses, misconfigurations, outdated firmware, and vulnerabilities.
5. Investigate the connected devices for possible vulnerabilities.
6. Where appropriate, demonstrate controlled exploitation of identified vulnerabilities on devices you own or have explicit permission to test.
7. Document your findings and recommend ways to fix the weaknesses discovered.
 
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
 

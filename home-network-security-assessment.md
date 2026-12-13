# Home Network Security Assessment
 
**Target:** Personal home network (192.168.0.0/24)
**Tooling:** Kali Linux + PentAGI (agentic recon/scanning pipeline), `arp-scan`, `nmap`, custom Python PoCs
**Scope:** Authorized assessment of own router and personally owned connected devices
**Status:** Final Deliverable
 
---
 
## Table of Contents
 
1. [Executive Summary](#executive-summary)
2. [Scope & Methodology](#scope--methodology)
3. [Network Discovery & Asset Inventory](#network-discovery--asset-inventory)
4. [Router Security Assessment](#router-security-assessment)
5. [Connected Device Vulnerability Assessment](#connected-device-vulnerability-assessment)
6. [Proof-of-Concept Exploitation](#proof-of-concept-exploitation)
7. [Remediation Roadmap](#remediation-roadmap)
8. [Appendix: Unified Findings Data](#appendix-unified-findings-data)
 
---
 
## Executive Summary
 
A full reconnaissance and vulnerability assessment was performed against a home network consisting of **7 active endpoints**: a cellular gateway/router, a Windows workstation, and five mobile/client devices.
 
| Asset | Role | Posture |
|---|---|---|
| `192.168.0.1` | Tozed Kangwei ZLT W154R PLUS (cellular gateway) | 🔴 **Vulnerable** — unauthenticated info disclosure |
| `192.168.0.127` | Windows workstation (`BLAQ`) | 🟢 Hardened |
| `192.168.0.102`, `.111`, `.185` | Apple mobile devices | 🟢 Minimal exposure |
| `192.168.0.105` | Android device (Samsung S24 Ultra) | 🟢 Minimal exposure |
| `192.168.0.139` | Unidentified endpoint | 🟢 No open ports |
 
**Headline finding:** The router's JSON-RPC API (`/cgi-bin/http.cgi`) allows unauthenticated retrieval of sensitive cellular telemetry — including **IMSI, IMEI, ICCID**, and **active session tokens** — via specific command IDs, despite administrative mutation commands correctly requiring authentication.
 
---
 
## Scope & Methodology
 
The engagement followed a standard four-phase methodology:
 
```mermaid
flowchart LR
    A[Discovery] --> B[Identification]
    B --> C[Vulnerability Assessment]
    C --> D[Exploitation PoC]
    D --> E[Reporting & Remediation]
```
 
1. **Discovery** — Layer 2 ARP sweep to enumerate live hosts on the subnet.
2. **Identification** — Reverse DNS, NetBIOS, and mDNS resolution; `nmap -sV -sC` service/version scans.
3. **Vulnerability Assessment** — Protocol enumeration, header/TLS inspection, firmware/version analysis, web app fuzzing (traversal, injection, XSS), JSON-RPC endpoint probing.
4. **Exploitation (PoC)** — Scripted, read-only demonstration of unauthenticated data exposure; administrative/mutating actions were **not** attempted beyond confirming they correctly reject unauthenticated requests.
5. **Reporting** — Consolidation of all findings into prioritized, actionable remediation guidance.
 
All testing was performed against infrastructure owned by the assessor with explicit authorization; no third-party systems were accessed.
 
---
 
## Network Discovery & Asset Inventory
 
### Network Configuration
 
| Property | Value |
|---|---|
| Interface | `eth0` |
| Scanner IP | `192.168.0.148` (Kali Linux) |
| Subnet | `192.168.0.0/24` |
| Gateway | `192.168.0.1` |
 
### Full Device Inventory
 
| IP Address | MAC Address | Vendor | Hostname | Open Ports / Services |
|---|---|---|---|---|
| 192.168.0.1 | `0C:61:F9:85:C1:CE` | Tozed Kangwei Tech | Gateway / Router | 80/tcp (HTTP), 443/tcp (HTTPS/TLS 1.3) |
| 192.168.0.102 | `0C:DB:EA:9F:BC:AA` | Apple, Inc. | Bigmike-iPhone | 49152/tcp, 62078/tcp (iphone-sync) |
| 192.168.0.105 | `5E:FF:6D:87:FC:9C` | Samsung / randomized MAC | Ofoegbu-s-S24-Ultra | 9080/tcp (filtered); all else closed |
| 192.168.0.111 | `08:C7:B5:41:0C:9E` | Apple, Inc. | BLAQ (Apple) | 49152/tcp, 62078/tcp |
| 192.168.0.127 | `30:05:05:D0:47:3D` | Microsoft/OEM | BLAQ (Windows Workstation) | 135, 139, 445/tcp (SMB 3.1.1, signing required), 2869/tcp (UPnP) |
| 192.168.0.139 | `B6:F7:9E:32:A8:4F` | Unknown | *(unresolved)* | All top-1000 ports closed/filtered |
| 192.168.0.185 | `3C:CD:40:A8:D2:7F` | Apple, Inc. | GABRIE | 49152/tcp, 62078/tcp |
 
**Discovery technique:** Layer 2 ARP scan (`arp-scan`) for host enumeration, followed by reverse DNS / NetBIOS / mDNS resolution for naming, and `nmap -sV -sC -T4` for service fingerprinting.
 
---
 
## Router Security Assessment
 
**Target:** `192.168.0.1` — Tozed Kangwei ZLT W154R PLUS (board `ZLT X17U`, firmware `4.2.3`)
 
### Architecture
 
- Frontend: Vue.js Single Page Application
- Backend: Centralized JSON-RPC gateway at `/cgi-bin/http.cgi`
- All management actions funnel through this single API surface
 
### What's Solid ✅
 
| Control | Status |
|---|---|
| TLS | TLS 1.3, `TLS_AES_256_GCM_SHA384`, X25519 key exchange, 4096-bit RSA |
| Security headers | HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, strict `Cache-Control` |
| Auxiliary protocols | SSH (22), Telnet (23), SNMP (161), UPnP (5000), TR-069 (7547) all closed/unresponsive |
| Directory traversal | Blocked — all payloads returned 400/404 |
| Command injection / XSS | Input sanitization neutralizes shell metacharacters and script payloads |
| Admin mutation commands | Correctly require `sessionId` (reboot, config write, firmware update all return `NO_AUTH`) |
| Password policy | Enforces length/complexity on admin credentials |
 
### What's Broken 🔴
 
**Critical: Unauthenticated JSON-RPC Information Disclosure**
 
The API accepts an **empty `sessionId`** for a subset of read-only commands, bypassing intended session validation:
 
| Command ID | Name | Data Exposed |
|---|---|---|
| `43` | Firmware/hardware metadata | Board model, firmware version |
| `80` | Branding status | Device logo/branding flags |
| `97` | Operational status | Basic status confirmation |
| `113` | System status | Network type (5G NSA), signal level, SIM status, operator (MTN-NG), uptime |
| `133` | Cellular telemetry | **IMSI, IMEI, ICCID**, serial number, WAN IP, APN, RSRP/RSSI/SINR/RSRQ |
| `134` | SIM/PIN status | PIN lock flag |
| `205` | Radio metrics | 4G/5G band & frequency detail |
| `232` | Session info | **Active session token**, timestamp |
 
Administrative/mutating commands (reboot, config write, logout) were tested and correctly rejected unauthenticated requests with `{"success": false, "message": "NO_AUTH"}` — the flaw is isolated to telemetry/status endpoints.
 
**Secondary finding:** Self-signed TLS certificate (`CN=TZKWYFGX`, valid 2025–2030) — functionally secure but will trigger browser trust warnings and cannot be externally validated.
 
**Related CVE context:** `CVE-2026-2035703` (CWE-78, command injection in `netcwmpd`/TR-069 via `IPPingDiagnostics.Host`) affects related Tozed ZLT X300 firmware. Not directly exploitable here since TR-069 (port 7547) is closed on this unit, but it indicates a pattern of weak input handling across the vendor's firmware line worth monitoring via future patches.
 
---
 
## Connected Device Vulnerability Assessment
 
### Windows Workstation — `192.168.0.127` (BLAQ)
 
| Check | Result |
|---|---|
| SMB version | 3.1.1 |
| SMB signing | ✅ Enabled & **required** — mitigates relay/MITM |
| Anonymous/null session enumeration | ✅ Blocked (`NT_STATUS_ACCESS_DENIED` via `smbclient`, `rpcclient`, `enum4linux`) |
| Legacy SMB vulns (MS10-061, MS10-054) | ✅ Not present / patched |
| Open ports | 135 (msrpc), 139 (netbios-ssn), 445 (microsoft-ds), 2869 (UPnP/SSDP), dynamic RPC 49665–49670 |
 
**Verdict:** Robust default hardening, no viable lateral-movement vector identified.
 
### Mobile & Client Devices
 
| Device | IP | Exposure |
|---|---|---|
| iPhone (Bigmike-iPhone) | 192.168.0.102 | `49152/tcp`, `62078/tcp` (Apple lockdown/sync — expected for trusted-network pairing) |
| Apple device (BLAQ) | 192.168.0.111 | Same as above |
| Apple device (GABRIE) | 192.168.0.185 | Same as above |
| Android (S24 Ultra) | 192.168.0.105 | `9080/tcp` filtered; no open attack surface |
| Unidentified host | 192.168.0.139 | No open ports in top-1000 scan |
 
**Verdict:** No vulnerable listening services, no exposed debug interfaces (e.g., ADB on 5555), minimal inbound attack surface across all client devices.
 
---
 
## Proof-of-Concept Exploitation
 
> Scope note: only **read-only, non-destructive** information-disclosure PoCs were executed, against infrastructure owned by the assessor. No configuration changes, reboots, or credential attacks were performed.
 
### Router: Unauthenticated Telemetry Extraction
 
A Python script (`tozed_exploit.py`) issued unauthenticated POST requests to the JSON-RPC endpoint:
 
```python
import requests
 
TARGET_URL = "http://192.168.0.1/cgi-bin/http.cgi"
 
def send_command(cmd_id, method="GET"):
    payload = {"cmd": cmd_id, "method": method, "sessionId": ""}
    headers = {"Content-Type": "application/json", "Accept": "application/json"}
    response = requests.post(TARGET_URL, json=payload, headers=headers, timeout=10)
    return response.json() if response.status_code == 200 else None
```
 
**Result:** Successfully retrieved, without any credentials:
 
- Hardware/firmware metadata (`ZLT X17U`, firmware `4.2.3`)
- System status (uptime, operator `MTN-NG`, signal level, SIM status)
- **IMSI, IMEI, ICCID**, device serial number
- WAN IP and APN configuration
- Full radio telemetry (RSRP/RSSI/SINR/RSRQ, band/frequency)
- An **active session token**
 
Administrative commands (reboot, config write) were probed with the same script and correctly returned `NO_AUTH` — confirming the vulnerability is scoped to information disclosure only, not full device takeover.
 
### Windows Workstation: Lateral Movement Attempt
 
SMB/RPC enumeration (`smbclient -N -L //192.168.0.127`, `rpcclient`, `enum4linux`) was attempted and **failed as expected** — `NT_STATUS_ACCESS_DENIED` on every anonymous attempt, confirming no lateral-movement path exists via SMB.
 
---
 
## Remediation Roadmap
 
### 🔴 High Priority
 
- **Patch/harden router JSON-RPC API** — enforce mandatory `sessionId` validation on commands `113`, `133`, `232` (and `43`, `80`, `97`, `134`, `205`), not just administrative mutation endpoints. Contact vendor for a firmware update if session enforcement can't be configured locally.
- **Rotate/invalidate exposed session tokens** — any token retrieved via command `232` should be treated as compromised.
- **Restrict router management interface** to a dedicated management VLAN or trusted-host allowlist if the router firmware supports it.
 
### 🟡 Medium Priority
 
- **Network segmentation / AP client isolation** — separate IoT/mobile devices from the workstation and router management plane to reduce lateral-movement blast radius.
- **Replace self-signed TLS certificate** on the router with one from a locally trusted CA to eliminate browser trust warnings.
- **Firewall SMB/RPC** on the Windows workstation to administrative subnets only, even though current signing/enumeration controls are solid (defense in depth).
- **Monitor for anomalous JSON-RPC traffic** — unexpected POSTs to `/cgi-bin/http.cgi` from unfamiliar user agents/IPs.
 
### 🟢 Low Priority
 
- Disable UPnP/SSDP (`2869/tcp` on the workstation; router UPnP already closed) where not actively needed.
- Disable Wi-Fi sync/pairing services on mobile devices when not in active use.
 
---
 
## Appendix: Unified Findings Data
 
```json
{
  "engagement_scope": {
    "network": "192.168.0.0/24",
    "total_active_devices": 7
  },
  "vulnerability_assessments": {
    "router_tozed_kangwei": {
      "target": "192.168.0.1",
      "endpoint": "/cgi-bin/http.cgi",
      "vulnerability_type": "Unauthenticated JSON-RPC Information Disclosure",
      "severity": "High",
      "vulnerable_commands": [113, 133, 232, 43, 80, 97, 134, 205],
      "mitigation_notes": "Administrative actions (reboot, logout, firmware updates) properly require authentication; read-only telemetry/identity endpoints do not."
    },
    "windows_workstation": {
      "target": "192.168.0.127",
      "vulnerability_type": "None identified",
      "hardening_controls": [
        "SMB signing enabled and required (SMB 3.1.1)",
        "Anonymous/null session enumeration blocked",
        "Current patch level, unnecessary legacy services disabled"
      ]
    }
  }
}
```
 
---
 
*Report compiled from an authorized assessment of personally owned infrastructure. All exploitation activity was limited to non-destructive, read-only proof-of-concept demonstrations.*
 

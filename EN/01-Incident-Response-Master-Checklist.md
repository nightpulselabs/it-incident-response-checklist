# Incident Response Master Checklist (EN)

**Organization:** `[COMPANY NAME]` · **Primary Domain:** `[PRIMARY DOMAIN]` · **Last Reviewed:** `[YYYY-MM-DD]`

> **Golden Rule:** Never power off compromised servers blindly (destroys volatile RAM evidence) and never communicate over potentially compromised channels (use Signal, WhatsApp, or voice calls on out-of-band phones if M365/AD is affected).

## 1. Severity Classification (P1–P4)

| Severity | Definition & Examples | Initial Response | Escalation |
| --- | --- | --- | --- |
| **P1 — Critical** | Active ransomware, Domain Admin compromise, widespread AD/M365 outage, confirmed data exfiltration | **Immediate (< 15 min)** | Incident Commander + Management + Cyber Insurance + Legal |
| **P2 — High** | Single compromised M365/Entra account, active BEC/invoice fraud, expired production SSL/SAML cert | **< 30 min** | Incident Commander + IT Lead + Management |
| **P3 — Medium** | Isolated malware quarantined by EDR, phishing wave without confirmed click | **< 2 hours** | IT Operations / Sysadmin |
| **P4 — Low** | Suspicious scan, policy violation, false positive | **Next business day** | Standard ticket queue |

## 2. The Golden Hour — First 60 Minutes (P1 / P2)

### Minutes 0–15: Verify, Declare & Preserve
- [ ] Confirm alert via at least two independent indicators (EDR, Event Log, Sign-In Log, user report).
- [ ] Assign an **Incident Commander (IC)** and a **Scribe** (record all timestamps in **UTC**).
- [ ] Switch coordination to an **out-of-band channel** (phone bridge / Signal).

### Minutes 15–30: Immediate Containment
- [ ] **Protect backups first:** Verify immutable/offline backups are air-gapped and unreachable.
- [ ] **Contain, do not destroy:** Isolate endpoints via EDR or unplug cables / disable switch ports.
- [ ] **Cut identity spread:** Revoke sessions (`Revoke-MgUserSignInSession`) and disable compromised accounts (never delete).
- [ ] Block malicious IPs, domains, and C2 egress at the perimeter firewall.

### Minutes 30–60: Escalate & Communicate
- [ ] Notify Executive Management and **Cyber Insurance 24/7 Hotline**.
- [ ] Start **Regulatory Clock** check: 24h NIS2 / Swiss BACS-NCSC early warning · 72h GDPR / revDSG report.
- [ ] Send short staff advisory if users must disconnect VPN or watch out for BEC/phishing.

## 3. Incident Response Roles (RACI)

| Role | Primary Owner | Backup Owner | Core Responsibility |
| --- | --- | --- | --- |
| **Incident Commander (IC)** | `[NAME / PHONE]` | `[NAME / PHONE]` | Overall command, containment sign-off |
| **Technical Lead (IT / SecOps)** | `[NAME / PHONE]` | `[NAME / PHONE]` | Isolation, forensics, recovery |
| **Scribe / Documentation** | `[NAME / PHONE]` | `[NAME / PHONE]` | UTC timeline, evidence SHA-256 hashes |
| **Executive Sponsor (CEO/MD)** | `[NAME / PHONE]` | `[NAME / PHONE]` | Budget, external comms sign-off |
| **Legal / DPO** | `[NAME / PHONE]` | `[NAME / PHONE]` | NIS2, GDPR, revDSG filings, law enforcement |

---
*Full 6 Technical Playbooks + 5 Comms/Regulatory Templates (PDF + DOCX + Obsidian): [Nightpulse Labs](https://nightpulselabs.com/guides/incident-response-playbook-kit.html)*

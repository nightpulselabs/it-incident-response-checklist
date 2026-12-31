# ⚡ IT Incident Response Master Checklist (Free · MIT · EN + DE)

**A free, 100% offline-ready Golden-Hour Triage Checklist, Severity Matrix (P1–P4), RACI Table & Emergency Contact Sheet for SMB IT teams, Sysadmins, and MSPs.**

Print it once, fill in your out-of-band phone numbers, and store it in your physical **Emergency Red Binder** — because when ransomware hits or AD/M365 goes down, cloud wikis are often unreachable.

---

## 📦 What's Included in This Free Repo (MIT License)

| File | Description |
| --- | --- |
| [`EN/01-Incident-Response-Master-Checklist.md`](EN/01-Incident-Response-Master-Checklist.md) | Complete **English** Golden-Hour Checklist (0–60 min), P1–P4 Severity Matrix, RACI & Playbook Router |
| [`DE/01-Notfall-Master-Checkliste.md`](DE/01-Notfall-Master-Checkliste.md) | Complete **German** Golden-Hour Checklist (0–60 Min.), Schweregrade P1–P4, RACI & Offline-Kontakte |
| [`Emergency-Contacts.csv`](Emergency-Contacts.csv) | Excel / LibreOffice-ready Out-of-Band Contact Sheet (`UTF-8`) for IT, Management, Cyber Insurance, DFIR & National CERTs |

---

## ⏱️ Quick Preview: The Golden Hour (First 60 Minutes)

### Minutes 0–15: Verify, Declare & Preserve
- [ ] Confirm the alert via at least two independent indicators (EDR, Event Log, Entra Sign-In Log, user report).
- [ ] Assign an **Incident Commander (IC)** and a **Scribe** (record all timestamps in **UTC**).
- [ ] Switch coordination to an **out-of-band channel** (phone bridge / Signal — never compromised M365 Teams/Email).

### Minutes 15–30: Immediate Containment
- [ ] **Protect backups FIRST:** Verify immutable/offline repositories are air-gapped and unreachable.
- [ ] **Contain, do not destroy:** Isolate endpoints via EDR or unplug cables / disable switch ports (leave RAM intact for forensics).
- [ ] **Stop identity spread:** Block sign-in and revoke active sessions (`Revoke-MgUserSignInSession`) — never delete compromised accounts.

### Minutes 30–60: Escalate & Start Regulatory Clock
- [ ] Brief Executive Management & call your **Cyber Insurance 24/7 Hotline** (often required *before* hiring external DFIR).
- [ ] Check statutory notification clocks: **24h** Early Warning (EU NIS2 / Swiss BACS-NCSC) · **72h** Data Breach Report (GDPR Art. 33 / Swiss revDSG).

---

## 🛡️ Need the Full 6 Technical Playbooks & NIS2 / GDPR / Swiss revDSG Templates?

This free checklist is an excerpt from the **[Nightpulse Labs IT Incident Response Playbook Kit (EN + DE)](https://nightpulselabs.com/guides/incident-response-playbook-kit.html)** (`$39` Standard / `$99` MSP White-Label):

- **6 Deep Technical Playbooks** with ready-to-run PowerShell & CLI commands (`PB-01` Ransomware, `PB-02` M365/Entra Compromise, `PB-03` Active Directory & Double `KRBTGT` Reset, `PB-04` BEC & Mail Spoofing, `PB-05` Expired SSL/SAML Certs, `PB-06` Clean-Room Backup Restore)
- **5 Ready-to-Send Comms & Regulatory Templates** (Executive SitRep, Staff Alert, Customer/BEC Notice, 24h/72h NIS2/GDPR/Swiss revDSG Filing, Post-Mortem CAPA)
- **All 3 Formats Included:** Print-Ready A4 PDFs + Editable Word (`.docx`) + Local-First Obsidian Vault

👉 **[Preview Free PDFs & Details](https://nightpulselabs.com/guides/incident-response-playbook-kit.html)** · **[Get the Full Kit on Gumroad ($39 / $99 MSP)](https://nightpulselabs.gumroad.com/l/incident-response-playbook-kit)** · **[NIS2 Complete Audit Pack ($139 / $349 MSP)](https://nightpulselabs.gumroad.com/l/nis2-complete-audit-pack)**

---

## License

MIT License — free to use, fork, customize, and print for your organization. See [`LICENSE`](LICENSE).

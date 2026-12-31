# IT-Notfall-Master-Checkliste (DE)

**Organisation:** `[FIRMENNAME]` · **Hauptdomain:** `[HAUPTDOMAIN]` · **Letzte Prüfung:** `[JJJJ-MM-TT]`

> **Goldene Regel:** Betroffene Server niemals blind ausschalten (löscht flüchtige RAM-Beweise) und niemals über potenziell kompromittierte Kanäle kommunizieren (Out-of-Band via Telefon / Signal nutzen).

## 1. Schweregrad-Klassifizierung (P1–P4)

| Schweregrad | Definition & Beispiele | Erstreaktion | Eskalation |
| --- | --- | --- | --- |
| **P1 — Kritisch** | Aktive Ransomware, Domain-Admin-Übernahme, AD-/M365-Ausfall, bestätigter Datenabfluss | **Sofort (< 15 Min.)** | Incident Commander + Geschäftsleitung + Cyber-Versicherung + Recht |
| **P2 — Hoch** | Kompromittiertes M365-/Entra-Konto, aktiver BEC-/Rechnungsbetrug, abgelaufenes SSL/SAML-Zertifikat | **< 30 Min.** | Incident Commander + IT-Leitung + Geschäftsleitung |
| **P3 — Mittel** | Isolierte Malware (durch EDR gestoppt), Phishing-Welle ohne Klick | **< 2 Stunden** | IT-Betrieb / Systemadministration |
| **P4 — Niedrig** | Auffälliger Scan, Richtlinienverstoß, Fehlalarm | **Nächster Arbeitstag** | Ticketsystem |

## 2. Die Golden Hour — Erste 60 Minuten (P1 / P2)

### Minuten 0–15: Verifizieren, Ausrufen & Sichern
- [ ] Alarm über mindestens zwei unabhängige Indikatoren bestätigen (EDR, Event-Log, Sign-In-Log, Benutzermeldung).
- [ ] **Incident Commander (IC)** und **Protokollführer (Scribe)** benennen (**UTC-Zeitstempel!**).
- [ ] Koordination auf **Out-of-Band-Kanal** verlegen (Telefonkonferenz / Signal).

### Minuten 15–30: Sofortige Eindämmung
- [ ] **Backups zuerst schützen:** Unveränderliche / Offline-Backups auf Air-Gap prüfen.
- [ ] **Eindämmen, nicht zerstören:** Systeme per EDR isolieren oder Netzwerkkabel ziehen / Switchport sperren.
- [ ] **Konto-Ausbreitung stoppen:** Sitzungen widerrufen (`Revoke-MgUserSignInSession`) und verdächtige Konten deaktivieren (nicht löschen).
- [ ] Bekannte Angreifer-IPs, Domains und C2-Ausgänge an der Firewall sperren.

### Minuten 30–60: Eskalieren & Meldefristen prüfen
- [ ] Geschäftsleitung & **24/7-Hotline der Cyber-Versicherung** informieren.
- [ ] **Meldefristen prüfen:** 24h NIS2 / BACS-NCSC Frühwarnung · 72h DSGVO / CH-revDSG Meldung.
- [ ] Kurze Mitarbeiter-Warnung senden (VPN trennen, BEC-Warnung).

## 3. Rollen im Ernstfall (RACI)

| Rolle | Hauptverantwortlich | Stellvertretung | Kernaufgabe |
| --- | --- | --- | --- |
| **Incident Commander (IC)** | `[NAME / TELEFON]` | `[NAME / TELEFON]` | Gesamtleitung, Freigabe Eindämmung |
| **Technischer Leiter (IT/SecOps)** | `[NAME / TELEFON]` | `[NAME / TELEFON]` | Isolation, Forensik, Recovery |
| **Protokollführer (Scribe)** | `[NAME / TELEFON]` | `[NAME / TELEFON]` | UTC-Zeitachse, SHA-256-Beweis-Hashes |
| **Geschäftsleitung** | `[NAME / TELEFON]` | `[NAME / TELEFON]` | Budget, externe Kommunikation |
| **Recht / DSB** | `[NAME / TELEFON]` | `[NAME / TELEFON]` | NIS2, DSGVO, revDSG, BACS, Polizei |

---
*Vollständiges Kit mit 6 Technik-Playbooks + 5 Kommunikations-/Meldevorlagen (PDF + DOCX + Obsidian): [Nightpulse Labs](https://nightpulselabs.com/guides/incident-response-playbook-kit.html)*

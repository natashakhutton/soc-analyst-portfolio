# SOC Analyst Portfolio — Natasha Hutton

Hands-on SOC investigation write-ups and learning journals from my cybersecurity training. I'm currently a cybersecurity trainee at Zaio Institute of Technology, building on 7+ years of experience in business operations, systems administration, and client-facing support (Salesforce Certified Admin).

I use this repo to document my investigation process — not just the conclusion, but the reasoning at each step: why I ruled things in or out, what evidence I trusted, and how I'd defend the call.

**Connect with me:** www.linkedin.com/in/natasha-k-hutton | natashakhutton@gmail.com

---

## Featured Investigation

### [CVE-2025-53770 — SharePoint ToolShell Auth Bypass & RCE](./writeups/sharepoint-toolshell-cve-2025-53770.md)
Critical severity | Confirmed RCE via endpoint process-tree analysis | MITRE ATT&CK mapped

A walkthrough of investigating a real, high-impact zero-day: from a single suspicious HTTP request to confirming full remote code execution by correlating network alerts with endpoint forensics.

---

## All Write-Ups

| Investigation | Severity | Type | Key Skill Demonstrated |
|---|---|---|---|
| [SharePoint ToolShell (CVE-2025-53770)](./writeups/sharepoint-toolshell-cve-2025-53770.md) | Critical | Web Attack / RCE | Endpoint process-tree forensics |
| [Lumma Stealer — ClickFix Phishing](./writeups/lumma-stealer-clickfix-phishing.md) | Critical | Data Leakage / Malware | Full kill-chain reconstruction |
| [CVE-2024-49138 Exploitation](./writeups/cve-2024-49138-privilege-escalation.md) | Medium | Privilege Escalation | Malware masquerading detection |
| [Check Point Arbitrary File Read (CVE-2024-24919)](./writeups/checkpoint-arbitrary-file-read.md) | High | Web Attack | Directory traversal analysis |
| [Deceptive Mail Phishing Alert](./writeups/phishing-deceptive-mail.md) | Medium | Phishing | Email + endpoint correlation |
| [VPN Connection from Unauthorized Country](./writeups/vpn-unauthorized-country.md) | Low | Unauthorized Access | Identity/access risk assessment |

## Learning Journals

| Topic | Platform | Focus |
|---|---|---|
| [Active Directory Fundamentals](./learning-journals/active-directory-fundamentals.md) | TryHackMe | Domains, GPOs, Kerberos/NetNTLM, trusts |

---

## Methodology

Every investigation in this repo follows the same structure:
1. **Alert triage** — understand what triggered detection and why
2. **Rule out false positives** — check for authorized activity before assuming malicious intent
3. **Threat intelligence enrichment** — VirusTotal, AbuseIPDB, and related sources
4. **Endpoint/network correlation** — confirm impact, not just intent
5. **Containment & escalation** — take the right action for the confirmed severity
6. **MITRE ATT&CK mapping** — frame findings in industry-standard terms

## Skills & Tools

`SIEM Alert Triage` `Threat Intelligence (VirusTotal, AbuseIPDB)` `Endpoint Forensics` `Log Analysis` `MITRE ATT&CK` `STIX 2.1` `Active Directory` `Incident Response` `Phishing Analysis`

---

*Investigations completed via LetsDefend SOC simulation platform and TryHackMe as part of hands-on cybersecurity training.*

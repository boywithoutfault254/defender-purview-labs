# Microsoft Defender & Purview Labs

Hands-on labs for learning Microsoft 365 security — Defender, Entra ID, and Purview — documented step by step so anyone can follow along and reproduce them in their own trial tenant.

**By Wayne Owino** — Diploma in Cybersecurity, Jaramogi Oginga Odinga University of Science and Technology (Class of 2026), based in Dubai, UAE.
📧 owinowendel@gmail.com · [LinkedIn](https://www.linkedin.com/in/wayne-owino-773b15299)

> ⚠️ Status: labs in progress. Each lab is published only after it has actually been completed and verified in a test tenant. Nothing here is copied from documentation without being tested.

## Why this repo exists

Most Defender/Purview learning material assumes you already work in a SOC. This repo is the opposite: a recent graduate building real, demonstrable skills in public — with the mistakes, fixes, and screenshots included — so other learners can see exactly how each control is configured and what it actually does.

## The lab plan (8 labs, ~4 weeks, one Microsoft 365 E5 trial)

| # | Lab | What it covers | Status |
|---|-----|----------------|--------|
| 1 | Tenant setup & hardening | E5 trial tenant, admin roles, baseline security settings | 🔜 Planned |
| 2 | Conditional Access & Identity Protection | MFA policies, sign-in risk, compliant-device rules | 🔜 Planned |
| 3 | Defender for Endpoint | Device onboarding, attack surface reduction, EDR basics | 🔜 Planned |
| 4 | Alert triage & incident response | Investigating alerts, incident queue workflow | 🔜 Planned |
| 5 | Defender for Office 365 | Safe Links/Attachments, anti-phishing policies | 🔜 Planned |
| 6 | KQL & custom detections | Hunting queries, custom detection rules | 🔜 Planned |
| 7 | Purview sensitivity labels & DLP | Labelling, data loss prevention policies | 🔜 Planned |
| 8 | Audit, eDiscovery & capstone | Audit log search, content search, end-to-end scenario | 🔜 Planned |

Each lab folder will contain: **objective → setup → steps → what broke & how I fixed it → verification → key takeaways**.

## How to use this repo

1. Start a free [Microsoft 365 E5 trial](https://www.microsoft.com/en-us/microsoft-365/enterprise/microsoft365-plans-and-pricing) (30 days — plan your time before activating).
2. Work through the labs in order; each builds on the previous tenant state.
3. Use only test users and fake data. Never experiment in a production tenant.

## Background I bring to this

- Penetration testing & vulnerability assessment: Kali Linux, Nmap, Wireshark/Tshark, Metasploit
- Network security: Snort IDS, iptables, VLAN segmentation, 802.1X
- Windows administration: Windows Server, Active Directory, deployment, PowerShell
- Industrial attachment: JOOUST Computer Lab 3 (April–August 2026)

## Roadmap beyond these labs

SOC foundations (Sentinel, MITRE ATT&CK mapping) → offensive refresh (OWASP/Burp Suite) → SC-900 → SC-200.

---

*Found an error or a better way to do a step? Open an issue — corrections welcome.*


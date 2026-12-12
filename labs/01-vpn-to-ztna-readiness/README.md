# Lab 01: Legacy VPN to ZTNA Readiness

> **Case study.** All companies are fictional. Regulations, frameworks, products and tools are real.

| | |
|---|---|
| **Client** | Arcline Structural Engineering |
| **Industry** | Architecture & engineering |
| **Environment** | 400 staff, a VPN appliance approaching end of life, CAD and analysis apps on-prem, a few SaaS apps, Entra ID as the identity provider |
| **Your role** | Zero Trust consultant |
| **Time** | 30–45 min |
| **Cost** | 🟢 Free, runs locally |
| **Learning rotation ID** | ZT-01 |

## The situation
Arcline's VPN appliance is end-of-life and has had serious vulnerabilities in the past year. Leadership is choosing between Zscaler Private Access and Prisma Access for ZTNA. Before any vendor demo, the CIO wants to know which applications are ready for a pilot and which will be painful.

## The ask
> "Which apps can go in the ZTNA pilot first, which need work, and why?"

## Regulatory & framework landscape
- **NIST SP 800-207:** Zero Trust architecture (per-session, per-app access via a policy decision point).
- **CISA Zero Trust Maturity Model 2.0:** pillars for identity, devices, networks, applications & workloads, and data.
- **Cyber insurance requirements:** VPN vulnerabilities and MFA on remote access are common underwriting questions.

## Industry controls to know
- App-by-app access instead of network access
- Strong identity (SSO + MFA) in front of every app
- Known application owner for every app
- Server-initiated and UDP-heavy apps flagged as harder cases for ZTNA

## Lab files provided
- `fixtures/app-inventory.csv`: 14 applications with users, protocol, ports, connection direction, auth method, owner, data class and hosting

All data is fictional.

## Your engagement tasks
1. Load the inventory and write a readiness score with explicit rules, e.g. +2 client-initiated TCP, +2 SAML/Kerberos auth, +1 owner known, −3 server-initiated, −2 no auth or shared/local accounts, −1 restricted data without MFA.
2. Assign each app to **Wave 1 (pilot)**, **Wave 2 (needs fixes)** or **Wave 3 / exception (redesign or keep on a legacy path)**, with the reason in plain English.
3. Map the blockers to CISA ZTMM pillars (e.g. shared admin passwords = Identity; owner left = Governance).
4. Write `READINESS_REPORT.md`: wave table, top blockers with fixes, a vendor-neutral note on how ZPA app segments or Prisma Access ZTNA would treat the hard cases (VoIP, SCCM push), and a pilot success-criteria list.

## Client deliverable
ZTNA readiness report with migration waves and blockers.

## Tools
Python (`csv`)

## 🎓 Certification alignment
| Cert | Domains reinforced |
|---|---|
| **CISM** | D1 Information Security Governance · D3 Information Security Program |
| **CISA** | D3 IS Acquisition, Development & Implementation |
| **CCSP** | D1 Cloud Concepts, Architecture & Design · D3 Cloud Platform & Infrastructure Security |
| **Vendor** | Zscaler ZPA / Prisma Access concepts (vendor-neutral) |

**Exam concepts to reinforce:**
- Zero Trust principles: never trust, always verify; least privilege per app
- Migration planning and change management
- Identity as the new perimeter

## 🎤 Interview drill
Answer each one out loud in under 90 seconds, then write your best answer in this README.
1. How would you move a 400-person firm off VPN to ZTNA? Where do you start?
2. Which apps are hard for ZTNA and why (server-initiated, UDP, legacy auth)?
3. Compare ZPA and Prisma Access ZTNA at a high level. What questions would you ask the customer to choose?

## Interview talking point
"I built a ZTNA readiness model for an engineering firm's VPN replacement, scoring 14 applications into pilot waves and mapping blockers to the CISA Zero Trust Maturity Model."

---
*When finished, add the write-up sections from [LAB_TEMPLATE.md](../../LAB_TEMPLATE.md) below: what I built, how to run, sample output, lessons learned, resume bullet.*

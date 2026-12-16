# Zero Trust Labs

Hands-on labs on **Zero Trust** with **Zscaler (ZIA, ZPA)** and **Palo Alto Prisma Access**: VPN replacement, policy by role, app segmentation, device posture and architecture testing.

**Each lab is a consulting case study.** A fictional client in a specific industry brings a real problem, and I solve it in 30–45 minutes with code, mapped to real frameworks, the **CISM / CISA / CCSP** domains I'm studying, and an interview drill.

**Cost: $0.** These products are enterprise-licensed, so the labs use offline inventories, policy simulators, and Terraform configs checked with `terraform validate` (no tenant or credentials). Free vendor training is linked in each lab where useful.

## Focus areas
| Area | Tools / Frameworks |
|---|---|
| Zscaler | ZIA URL/cloud-app policy, ZPA app segments and access policy (Terraform providers, validated offline) |
| Palo Alto Prisma Access | Mobile users, ZTNA, design and configuration as code |
| Identity & posture | SSO/MFA, device posture, conditional access logic |
| Frameworks | NIST SP 800-207, CISA Zero Trust Maturity Model 2.0, NIST SP 1800-35 |

## Labs
One vendor at a time: the Palo Alto and Zscaler labs are separate tracks. Lab numbers stay the same.

### Zero Trust foundations (before choosing a vendor)
| # | Lab | Client (fictional) | Industry | Tools | Rotation ID | Status | Cost |
|---|---|---|---|---|---|---|---|
| 01 | [Legacy VPN to ZTNA Readiness](labs/01-vpn-to-ztna-readiness/) | Arcline Structural Engineering | Architecture & engineering | Python, app inventory | ZT-01 | Brief ready | 🟢 |
| 05 | Identity & Device Posture Policy Engine | — | Consultancy | Python policy simulator | ZT-05 | Brief coming | 🟢 |
| 06 | Zero Trust Architecture for a Merger: Segmentation Testing | — | Merger (two firms) | Python, test plans | ZT-06 | Brief coming | 🟢 |
| 07 | [Vendor Access: VPN to ZTNA, with NAC](labs/07-vendor-access-ztna-nac/) | Larkspur Compute | AI inference provider | Python, policy simulation | ZT-07 | Brief ready | 🟢 |

### Palo Alto Prisma Access
| # | Lab | Client (fictional) | Industry | Tools | Rotation ID | Status | Cost |
|---|---|---|---|---|---|---|---|
| 04 | Prisma Access Mobile User Design | — | Regional bank | Design doc, config as code | ZT-04 | Brief coming | 🟢 |

### Zscaler
| # | Lab | Client (fictional) | Industry | Tools | Rotation ID | Status | Cost |
|---|---|---|---|---|---|---|---|
| 02 | ZIA URL & Cloud App Policy by Role (Terraform) | — | Travel agency | Terraform (zia provider), validate only | ZT-02 | Brief coming | 🟢 |
| 03 | ZPA App Segments for Contractors (Terraform) | — | Design studio | Terraform (zpa provider), validate only | ZT-03 | Brief coming | 🟢 |

*Briefs marked "coming" are written just before I start each lab, so each lab can build on what the previous one taught.*

## Related repos
- [grc-daily-labs](https://github.com/C0nf-t/grc-daily-labs): GRC, IT audit and compliance-as-code case studies
- [network-security-automation-labs](https://github.com/C0nf-t/network-security-automation-labs) · [cloud-security-labs](https://github.com/C0nf-t/cloud-security-labs) · [zero-trust-labs](https://github.com/C0nf-t/zero-trust-labs) · [cyber-risk-labs](https://github.com/C0nf-t/cyber-risk-labs)
- Certification journeys: [CISSP](https://github.com/C0nf-t/CISSP_Journey) · [CCSP](https://github.com/C0nf-t/CCSP_Journey) · [CISM](https://github.com/C0nf-t/CISM_Journey)

## Structure
```
labs/NN-lab-name/README.md   # case study brief + my write-up
labs/NN-lab-name/fixtures/   # fictional input data (where provided)
LAB_TEMPLATE.md
```

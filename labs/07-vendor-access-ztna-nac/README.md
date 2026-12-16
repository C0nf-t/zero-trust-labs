# Lab 07: Vendor Access: VPN to ZTNA, with NAC

> **Case study.** All companies and data are fictional. Regulations, frameworks, products and tools are real.

| | |
|---|---|
| **Client** | Larkspur Compute |
| **Industry** | AI inference provider (customers call its models through an API) |
| **Environment** | Five data center vendors on a legacy VPN; wired and Wi-Fi access control at three sites |
| **Your role** | Zero trust network engineer |
| **Time** | 45 min |
| **Cost** | 🟢 Free. Runs locally against saved data. No cloud account, firewall or switch needed. |
| **Learning rotation ID** | ZT-07 |

## The situation
Cooling, power, optics and remote-hands vendors all need to reach equipment at Larkspur's data centers. They use an old VPN. Some accounts can reach far more than one device, and no one reviews the sessions. On-site, devices that cannot log in are let onto the network by MAC address.

## The ask
> "Give every vendor exactly what they need and nothing else. And tell me if anything in these logs should worry me today."

## Framework landscape
- **NIST SP 800-207:** per-session access, based on identity and device.
- **NIST SP 800-53 Rev. 5 AC-17** (remote access), **AC-20** (external systems), **IA-3** (device identification), **MA-4** (nonlocal maintenance), **PS-7** (external personnel).
- **CISA Zero Trust Maturity Model 2.0:** Identity, Devices and Networks pillars.
- **NIST SP 800-161 Rev. 1:** supply chain risk.

## Ideas to know
- **VPN gives a network; ZTNA gives an application.** Vendors should never see the rest of the network.
- **MAC bypass is identification, not authentication.** A MAC address can be copied, so check that the device behaves like what it claims to be.
- **EAP-TLS beats passwords.** A certificate on the device cannot be phished.
- **Time-bound access.** Open it for the approved work, then close it.

## Lab files provided
| File | What it is |
|---|---|
| `fixtures/vendors.csv` | What each vendor is for, the one host and service they need, contract end and time limit |
| `fixtures/vpn-accounts.csv` | Accounts, what they can reach, MFA, and last login |
| `fixtures/vpn-sessions.csv` | Recent sessions |
| `fixtures/nac-events.csv` | Wired and Wi-Fi admission events |

Some of the data is clean and some isn't. Finding which, and proving it, is the lab.

## Your engagement tasks
1. **Compare access with need (`vendor_review.py`).** Flag accounts that are too broad, shared, missing MFA, dormant or past the contract end. Use 2026-12-15 as today.
2. **Review the sessions.** Check destination, length, contract date, location and overlap. Decide which one you would escalate right now, and write that message.
3. **Review the NAC events.** Find the device that is not what it claims, the weak login method and the device on the wrong network.
4. **Design the ZTNA policy (`policy.csv`).** One row per vendor: who, which application, which device checks, which hours, who approves, what gets recorded. Default deny.
5. **Simulate it.** Run the recent sessions against your policy. Legitimate work should pass and the rest should be blocked, with a reason.
6. **Plan the move.** Order the vendors, run both in parallel, set a rollback and a VPN shutdown date. Include emergency access for when the ZTNA service is down.

## Work with AI, then check it
Use an AI assistant on at least one task if you like. Keep a short `ai-log.md`: what you asked for, what it got wrong or left out, and how you caught it. Write at least one test with an answer you worked out by hand. You have to be able to explain every line without the assistant.

## Client deliverable
An access review, an escalation note, a policy table with simulation results, and a cutover plan.

## Tools
Python 3 standard library. Optional: write one policy for the Zscaler (`zpa`) Terraform provider and run `validate`.

## 🎓 Certification alignment
| Cert | Domains reinforced |
|---|---|
| **CISM** | D2 Information Security Risk Management · D3 Information Security Program (third parties) |
| **CCSP** | D4 Cloud Application Security (identity and access) · D5 Cloud Security Operations |
| **Vendor** | PCNSE (held): remote access and User-ID concepts |

## 🎤 Interview drill
Answer each one out loud in under 90 seconds, then write your best answer in this README.
1. How would you give a cooling vendor access to one controller in a data center?
2. What is the difference between VPN and ZTNA, and where does ZTNA fall short?
3. How do you handle devices that cannot do 802.1X?
4. Two sessions from one vendor account overlap in different countries. What do you do first?

## Interview talking point (once it's finished)
"In a lab I moved five data center vendors from broad VPN access to one application each, then replayed real session records against the policy to prove that legitimate work passed and the suspicious sessions were blocked."

---
*When finished, add the write-up sections from [LAB_TEMPLATE.md](../../LAB_TEMPLATE.md) below: what I built, how to run, sample output, lessons learned, resume bullet.*

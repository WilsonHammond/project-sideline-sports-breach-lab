# Executive Brief

## Incident

The Harbor City Monarchs, a fictional professional sports franchise valued at approximately $6.4 billion, experienced a cloud identity compromise originating from a third-party hospitality vendor.

The attacker used a stolen BlueGate Events credential to access the Monarchs' Microsoft 365 environment. The account had more access than its role required and remained outside the organization's strongest authentication policy. The attacker registered a rogue authentication method, searched SharePoint, downloaded sensitive files, and created a mailbox rule that concealed security notifications.

## Scope

The investigation identified potential exposure of:

- 18,742 premium customer and sponsor records
- 2,316 payment-token references
- Executive travel schedules
- Contract negotiation files
- Hospitality staffing records
- Sponsor activation plans

No evidence showed modification of ticket inventory, player medical records, or payroll systems.

## Business Consequences

The event disrupted premium hospitality operations before a home game, required emergency account resets, delayed sponsor communications, and triggered outside legal, forensic, and public relations support.

Estimated total cost: **$14.8 million**

| Cost Category | Estimate |
|---|---:|
| Forensics and legal support | $2.6M |
| Customer notification and monitoring | $1.9M |
| Game-day operational disruption | $3.4M |
| Contract and sponsor impact | $4.1M |
| Security modernization | $2.8M |

## Root Cause

The principal cause was weak governance over third-party identities. The vendor account retained broad access, lacked phishing-resistant MFA, and was not reviewed through a consistent access certification process.

## Decision Required

Leadership should approve a 120-day remediation program centered on:

1. Phishing-resistant MFA for all privileged and external identities
2. Conditional access based on device, location, and risk
3. Quarterly access reviews for vendors and sponsors
4. Centralized security logging with defined retention
5. Data classification and download controls
6. Formal third-party offboarding and contract security clauses

## Risk Position

- Inherent risk: **20 / 25, Critical**
- Target residual risk: **8 / 25, Moderate**
- Executive owner: Chief Information Security Officer
- Business co-owner: Chief Operating Officer

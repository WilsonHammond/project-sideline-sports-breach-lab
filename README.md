# Project Sideline

## Cybersecurity Incident Response and GRC Lab

**Project Sideline** is a fictional breach investigation involving the **Harbor City Monarchs**, a professional sports franchise valued at approximately **$6.4 billion**.

The scenario examines how a compromised third-party identity can move through a modern sports organization, exposing ticketing operations, premium hospitality records, executive communications, and game-day continuity.

> This project is fictional. The organization, people, systems, logs, and events were created for educational and portfolio purposes.

## Executive Scenario

A threat actor compromises an account belonging to **BlueGate Events**, a hospitality vendor supporting premium suites and sponsor experiences. Because the account retained broad access and lacked phishing-resistant multifactor authentication, the attacker enters the Monarchs' cloud environment, registers a rogue authentication method, downloads sensitive files, and creates an inbox rule to conceal activity.

The intrusion is detected 11 days later after an impossible-travel alert, unusual SharePoint downloads, and suspicious mailbox behavior converge.

## Business Impact

- 18,742 premium customer and sponsor records potentially exposed
- 2,316 payment-token reference records accessed
- Executive travel and contract documents downloaded
- Ticketing and hospitality workflows disrupted before a home game
- Estimated incident cost: **$14.8 million**
- Initial inherent risk score: **20 / 25, Critical**
- Residual risk after treatment: **8 / 25, Moderate**

## Portfolio Deliverables

| Deliverable | Purpose |
|---|---|
| [Executive Brief](docs/executive_brief.md) | Board-level summary of the incident and business decisions |
| [Incident Report](docs/incident_report.md) | Full technical and operational narrative |
| [Risk Treatment Plan](docs/risk_treatment_plan.md) | Prioritized remediation with ownership and deadlines |
| [Control Mapping](docs/control_mapping.md) | NIST CSF 2.0, NIST SP 800-53, and ISO/IEC 27001 alignment |
| [Lessons Learned](docs/lessons_learned.md) | Governance and operational improvements |
| [Risk Register](docs/risk_register.csv) | Quantified risks before and after treatment |
| [Evidence Log](evidence/synthetic_event_log.csv) | Synthetic timeline used for analysis |
| [Detection Queries](detections/detection_queries.md) | Example KQL-style detections |
| [Architecture](docs/architecture.md) | Simplified environment and attack path |

## Skills Demonstrated

- Incident response and evidence analysis
- Governance, risk, and compliance
- Third-party risk management
- Identity and access management
- Business impact analysis
- Executive communication
- NIST CSF 2.0 mapping
- NIST SP 800-53 control selection
- ISO/IEC 27001:2022 alignment
- Detection engineering concepts
- Corrective action planning

## Incident at a Glance

```mermaid
flowchart LR
    A[Vendor mailbox phished] --> B[Cloud account compromised]
    B --> C[Rogue MFA method registered]
    C --> D[SharePoint reconnaissance]
    D --> E[Premium customer data downloaded]
    D --> F[Executive files downloaded]
    B --> G[Inbox rule hides alerts]
    E --> H[Identity analytics alert]
    F --> H
    G --> H
    H --> I[Containment and investigation]
```

## Key Finding

The breach was enabled less by a single technical failure than by a chain of governance gaps: excessive vendor access, incomplete access reviews, weak authentication requirements, fragmented logging, and unclear ownership of third-party identities.

## Recommended Priority

The Monarchs should immediately require phishing-resistant MFA for privileged and external identities, enforce conditional access, reduce vendor permissions, centralize logs, and place third-party accounts under formal lifecycle governance.

## Author

**Wilson Hammond Jr.**  
Cybersecurity and GRC Portfolio Project

# Incident Report

## 1. Organization

The Harbor City Monarchs are a fictional professional sports franchise valued at approximately $6.4 billion. Their technology environment supports ticketing, premium hospitality, sponsorships, media operations, finance, stadium access, merchandising, and executive administration.

## 2. Incident Classification

- **Type:** Cloud identity compromise and data exfiltration
- **Severity:** SEV-1
- **Primary vector:** Third-party credential phishing
- **Affected environment:** Microsoft 365, Entra ID, Exchange Online, SharePoint Online
- **Detection delay:** 11 days
- **Data impact:** Confidential customer, sponsor, payment-reference, and executive records

## 3. Initial Access

A BlueGate Events coordinator received a counterfeit document-sharing message. The user entered credentials into a cloned sign-in page. The attacker authenticated through a legacy vendor access path that did not require phishing-resistant MFA.

## 4. Persistence

The attacker registered a new authentication method and created an Exchange inbox rule that moved messages containing “security,” “unusual sign-in,” and “verification” into the RSS Feeds folder.

## 5. Discovery and Collection

The attacker searched SharePoint for terms including:

- suite holders
- sponsor contracts
- executive travel
- renewal list
- payment token
- credential
- stadium access

The actor downloaded 4.7 GB of data over several sessions.

## 6. Detection

Detection occurred when the following signals were correlated:

- Impossible travel between Florida and an overseas IP address
- New MFA registration from an unmanaged device
- High-volume SharePoint downloads
- Mailbox rule creation
- Access outside the vendor's normal hours
- Search activity inconsistent with the user's role

## 7. Containment

The response team:

1. Disabled the vendor identity
2. Revoked active sessions and refresh tokens
3. Removed the rogue authentication method
4. Deleted the malicious inbox rule
5. Suspended BlueGate Events access
6. Restricted SharePoint external sharing
7. Preserved audit logs and mailbox evidence
8. Engaged legal counsel and external incident responders

## 8. Eradication and Recovery

The Monarchs reset all vendor credentials, moved external users into a dedicated access policy, enforced stronger authentication, reviewed SharePoint permissions, and restored hospitality workflows using verified accounts.

## 9. Root-Cause Analysis

### Primary Cause

Third-party identity governance failed to match the sensitivity of the data and systems accessible to the vendor.

### Contributing Factors

- Excessive standing access
- Weak authentication policy for external users
- Incomplete quarterly access reviews
- Limited alert correlation
- Broad SharePoint permissions
- Inadequate data classification
- Retention gaps in cloud audit logs
- Security clauses absent from the vendor agreement

## 10. Impact Assessment

| Asset | Confidentiality | Integrity | Availability | Result |
|---|---|---|---|---|
| Premium customer records | High | Low | Low | Data exposure |
| Sponsor contracts | High | Low | Low | Negotiation risk |
| Ticketing platform | Medium | Medium | High | No direct compromise |
| Hospitality operations | Medium | Low | High | Temporary disruption |
| Executive travel files | High | Low | Low | Personal safety concern |

## 11. Conclusion

The incident demonstrates how a lightly governed vendor account can become a bridge into high-value business systems. The strongest corrective action is a governance program that treats external identities as temporary, monitored, least-privilege access paths rather than ordinary employee accounts.

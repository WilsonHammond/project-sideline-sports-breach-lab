# Environment and Attack Path

```mermaid
flowchart TB
    Vendor[BlueGate Events User]
    Phish[Credential Phishing Site]
    Entra[Entra ID]
    Mail[Exchange Online]
    SP[SharePoint Online]
    CRM[Premium Hospitality CRM]
    SIEM[Security Information and Event Management]
    SOC[Security Operations Center]

    Vendor --> Phish
    Phish --> Entra
    Entra --> Mail
    Entra --> SP
    SP --> CRM
    Entra --> SIEM
    Mail --> SIEM
    SP --> SIEM
    SIEM --> SOC
```

## Trust Boundary Weakness

The external identity crossed from a vendor-managed endpoint into the Monarchs' cloud environment without device trust, phishing-resistant MFA, or narrowly scoped access.

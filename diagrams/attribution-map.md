# Case 001 — Evidence Relationship Map

**Case:** Social Media & Digital Footprint Investigation
**Subject:** Fictional individual — Jordan Ellis
**Classification:** Simulated OSINT training exercise

## Attribution and corroboration diagram

```mermaid
flowchart LR

    A["Source A<br/>Professional profile<br/>@jordan.ellis"]

    B["Source B<br/>Photography account<br/>@jellis.visuals"]

    C["Source C<br/>Microblogging account<br/>@jellis_88"]

    P["Fictional portfolio<br/>Jordan Ellis"]

    D["E-012<br/>Contributor page"]

    G["E-013<br/>Contributor submission policy"]

    E["E-014<br/>Event announcement"]

    W["E-011<br/>Westbridge Creative<br/>Staff directory"]

    J["Historical staff listing<br/>Jordan Ellis<br/>Marketing Coordinator"]

    A -->|"E-008: links to portfolio"| P

    B -->|"E-010: links to portfolio"| P

    D -->|"E-012: lists Source C handle"| C

    D -->|"E-012: lists portfolio"| P

    G -.->|"Limits independent verification"| D

    E -->|"Corroborates photographer and portfolio;<br/>does not mention Source C"| P

    W -->|"Independently published employment listing"| J

    classDef profile fill:#dceafe,stroke:#2563eb,color:#172554

    classDef portfolio fill:#dcfce7,stroke:#16a34a,color:#14532d

    classDef qualification fill:#fef3c7,stroke:#d97706,color:#78350f

    classDef corroboration fill:#f3e8ff,stroke:#9333ea,color:#581c87

    classDef independent fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B,C profile

    class P portfolio

    class G qualification

    class E corroboration

    class W,J independent
```

## Diagram legend

- **Solid arrows:** Published links, listings, or associations between sources and information.
- **Dashed arrows:** Qualifications or limitations affecting the evidentiary weight of a source.
- Relationships shown do not establish verified identity or account ownership.

## Interpretation

- **Sources A and B:** Both link to the same fictional portfolio, establishing a strong published association between those profiles.
- **Source C:** The contributor page (E-012) lists both the `@jellis_88` handle and the portfolio. This creates a published association, but the contributor submission policy (E-013) indicates that submitted information is not independently authenticated.
- **Event announcement (E-014):** Corroborates the photographer and portfolio association but does not reference Source C's handle.
- **Westbridge Creative directory (E-011):** Independently supports a historical staff listing for a Jordan Ellis. It does not independently establish that the employee controls any of the social-media profiles.

## Key attribution limitation

The diagram illustrates relationships among published information, not verified account ownership. The evidence supports associations among the profiles and portfolio, but does not establish that all three profiles are controlled by the same individual.

*All people, accounts, organizations, websites, and evidence in this case are fictional and were created for training purposes.*
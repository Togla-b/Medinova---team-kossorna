
### System Context Diagram – MediNova

```mermaid
flowchart TB
    P["Patient"]
    L["Läkare / Vårdpersonal"]
    A["Administrativ personal"]

    PORT["Patientportal"]
    JOUR[("Patientjournaler")]
    LAB["Diagnostik / Labbresultat"]
    BOOK["Bokningssystem"]

    FK["Försäkringskassan"]
    EXT["1177"]
    BET["Betaltjänster"]

    P -->|"DF-01: Loggar in / använder portalen"| PORT
    PORT -.->|"Hämtar patientdata?"| JOUR
    LAB -.->|"Provsvar till journal?"| JOUR
    PORT -.->|"DF-02: Bokning?"| BOOK

    L -->|"Läser / dokumenterar"| JOUR
    L -->|"Beställer / granskar prover"| LAB
    L -.->|"Ombokning vid behov?"| BOOK
    A -.->|"Bokning / ombokning?"| BOOK
    A -->|"Patientchatt"| PORT

    L -.->|"Medicinska intyg"| FK
    A -.->|"Administrativa ärenden?"| FK

    EXT -.->|"Bokningar / remisser?"| BOOK
    BOOK -.->|"Betalningar?"| BET
```

### Teckenförklaring

- **Heldragen pil:** Känt verksamhetsflöde enligt klientinformationen.
- **Streckad pil:** Antagen koppling eller arbetssätt som behöver verifieras.
- **Cylinder:** Datalager, exempelvis patientjournaler.
- **Frågetecken:** Något vi ännu inte har fått bekräftat.

**Observera:** Diagrammet är preliminärt. Vi behöver verifiera systemkopplingarna och vilka behörigheter läkare och administrativ personal har.

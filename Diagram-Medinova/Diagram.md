
### System Context Diagram – MediNova

```mermaid
flowchart TB
    P["Patient"]
    L["Läkare / Vårdpersonal"]
    PORT["Patientportal"]
    JOUR[("Patientjournaler")]
    LAB["Diagnostik / Labbresultat"]
    BOOK["Bokningssystem"]

    P -->|"DF-01: Loggar in / använder portalen"| PORT
    PORT -.->|"Hämtar patientdata?"| JOUR
    LAB -.->|"Resultat till journal?"| JOUR
    PORT -.->|"DF-02: Bokning?"| BOOK

    L -->|"Läser / dokumenterar"| JOUR
    L -->|"Beställer / granskar prover"| LAB
```

### Teckenförklaring

- **Heldragen pil:** Känt verksamhetsflöde enligt klientens beskrivning.
- **Streckad pil:** Antagen teknisk koppling som behöver verifieras.
- **Cylinder:** Datalager, exempelvis patientjournaler.

**Observera:** Diagrammet är preliminärt. Vi behöver fortfarande verifiera hur systemen kommunicerar, var labbresultaten lagras och hur behörigheterna fungerar.

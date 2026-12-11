# Diagram – MediNova

## 1. MediNovas tillgångs- och systemdiagram (2026-12-10)

Officiellt diagram från MediNova som visar systemets tillgångar (A01–A16) och nätverkszoner, bl.a. *Internet* och *Internal network*. Detta diagram gäller. Tillgångarna beskrivs i Living Document, avsnitt 1.3.

![MediNovas tillgångsdiagram](Medinova-tillgangsdiagram.png)

## 2. Vårt tidigare utkast (före MediNovas diagram)

*Sparas som historik. Utkastet byggde på antaganden innan vi fick MediNovas officiella diagram.*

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

**Observera:** Utkastet var preliminärt och har ersatts av MediNovas diagram ovan.
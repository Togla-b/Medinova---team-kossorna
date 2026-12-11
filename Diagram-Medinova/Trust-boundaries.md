# Trust Boundaries – MediNova

Källa: MediNovas tillgångs- och systemdiagram (lärarens diagram, 2026-12-10), se [Diagram.md](Diagram.md). Definitionen följer workshop System Context, bild 13: en trust boundary är en gräns där förtroende eller kontrollförutsättningar förändras. En gräns kan också gå mellan roller, inte bara mellan nätverk.

Vi har delat in det i fyra gränser: External, Supplier, Management och Internal. Inne i Internal finns också rollgränser.

## External Trust Boundary
Området utanför MediNova med minimal kontroll. Inkluderar internet (A03), patientens enhet och betaltjänsten (E-009).  
**Kan lita på**: Ingenting före inloggning – vem som helst på internet kan låtsas vara patient. Förtroende uppstår först efter autentisering via identitetstjänsten (**A06**).  
**Kan inte lita på**: Att patientens enhet är säker eller att användaren är den som den utger sig för att vara. Kommunikation över internet kan utsättas för exempelvis MITM-attacker.  
**Kontrolleras av**: Inte MediNova. Patienten har hand om sin egen enhet, men MediNova styr inte över internet eller betaltjänsten.  
**Flöden som passerar**:  
- **F1** Internet ↔ Patient portal (A04, DMZ) – användaråtkomst  
- **F10** Users ↔ Identity provider (A06) – inloggning, MFA, tokens

## Supplier Trust Boundary (IT-leverantör + Microsoft 365)
Outsourcad drift, molntjänster och identitetshantering.  
**Kan lita på**: Microsoft 365 levererar identitetstjänster enligt avtal (antagande A-011).  
**Kan inte lita på**: Privilegierad åtkomst, loggning av patientdata, konfiguration.  
**Kontrolleras av**: Delat ansvar – IT-leverantören och Microsoft hanterar drift och infrastruktur; MediNova styr själv MFA, behörigheter, loggning och avtalskrav (preliminärt – inte verifierat).  
**Flöden som passerar**:  
- **A02 → A11** Leverantörspersonal ↔ Admin systems, fjärradministration. Pilen har inget F-nummer i diagrammet. Backupåtkomst behöver verifieras (A-009).  
- **F3** Identity provider (A06) ↔ Email & collaboration (A07) – autentisering och synk. Flödet finns i diagrammet, men diagrammet placerar båda inom Internal network. Att A07 är Microsoft 365 och ligger utanför MediNovas kontroll är vår analys (A-008), inte något diagrammet visar.

## Management Trust Boundary
Vi gör Management network (A11) till en egen gräns. I diagrammet står det "restricted, higher privileges", och härifrån kan man styra de interna systemen. Kommer någon in här kan de nå patientdata utan att passera fler gränser.  
**Kan lita på**: Att bara behöriga administratörer når zonen (antagande, inte verifierat).  
**Kan inte lita på**: Att leverantörens konton och verktyg (RMM) har MFA och loggas.  
**Kontrolleras av**: MediNova och IT-leverantören, men vi vet inte vem som ansvarar för vad (U-004).  
**Flöden som passerar**:  
- **F4** Management network (A11) ↔ Internal network – administration

## Internal Trust Boundary
Kliniska arbetsflöden, journaler och internt samarbete inom MediNova.  
**Kan lita på**: Att interna roller och behörigheter är korrekt tilldelade (antagande A-010).  
**Kan inte lita på**: Insiderhot, felaktig åtkomst mellan roller.  
**Kontrolleras av**: MediNova (interna roller).  
**Zoner som behöver hållas isär**: DMZ (lägre förtroende) och Internal network (betrott). Management network behandlas som egen gräns ovan.  
**Flöden som passerar**:  
- **F2** DMZ ↔ Internal network – applikationstrafik

### Rollgränser inom Internal
Även om alla sitter på samma interna nät ska inte alla roller komma åt samma data.

| Roll | Ska nå | Ska inte nå | Varför gränsen är viktig |
|---|---|---|---|
| Patient (A01, efter inloggning) | Sin egen journal och sina bokningar | Andra patienters data | CS-002: patienter ska bara se sina egna journaler |
| Vårdpersonal | Journaler för patienter de vårdar (A08, A09) | Admin systems, nyckelhantering | Man ska bara se patienter man vårdar |
| Administrativ personal | Bokning och vårdtjänster (A10) | Journalinnehåll (A08) | Bokning kräver inte medicinsk information |
| IT-admin / leverantör (A02) | Drift, backup, loggar (A11, A13, A15) | Läsa journalinnehåll | Admin-rättigheter ska inte betyda att man kan läsa journaler |

Rollerna är vårt förslag (antagande A-010), inte verifierade.

## Gränser för flödena F1 till F10

| Flöde | Från ↔ till | Gräns som passeras | Kommentar |
|---|---|---|---|
| F1 | Internet ↔ Patient portal (A04) | External | Opålitlig trafik in i DMZ |
| F2 | DMZ ↔ Internal network | Internal | Från lägre till högre förtroende |
| F3 | Identity provider (A06) ↔ Email (A07) | Supplier | Microsoft 365 enligt vår analys (A-008) |
| F4 | Management network (A11) ↔ Internal network | Management | Privilegierad administration |
| F5 | EHR (A08) ↔ Patient data repository (A09) | Ingen nätverksgräns, rollgräns | Vem som får läsa och skriva journaldata |
| F6 | Repository (A09) ↔ Appointment services (A10) | Ingen nätverksgräns, rollgräns | Bokning ska inte ge åtkomst till journalinnehåll |
| F7 | Internal systems ↔ Logging & monitoring (A15) | Ingen nätverksgräns, möjligen Supplier | Oklart om leverantören övervakar SIEM (U-024) |
| F8 | Internal systems ↔ Backup storage (A13) | Ingen nätverksgräns, möjligen Supplier | Leverantören kan ha backupåtkomst (A-009) |
| F9 | Key management (A14) ↔ Databases/Backups | Ingen nätverksgräns, högsta förtroende | Oklart vem som har nycklarna (U-025) |
| F10 | Users ↔ Identity provider (A06) | External | Inloggning, MFA och tokens |

Nya okända som vi lägger in i A/E/U-loggen:
- U-024: Vem övervakar loggarna i SIEM (A15), MediNova eller IT-leverantören?
- U-025: Vem administrerar nyckelhanteringen (A14) och har leverantören åtkomst till nycklarna?

## Diagram med gränserna inritade

Jag har förenklat medinovas diagram och ritat in gränserna som rutor.

```mermaid
flowchart LR
    subgraph EXT["External Trust Boundary"]
        A01["Patienter (A01)"]
        A03["Internet (A03)"]
        PAY["Betaltjänst (E-009) ?"]
    end

    subgraph SUP["Supplier Trust Boundary (enligt vår analys, A-008)"]
        A02["Leverantörspersonal (A02)"]
        A07["Email & collaboration / M365 (A07)"]
    end

    subgraph MGMT["Management Trust Boundary"]
        A11["Admin systems (A11)"]
    end

    subgraph DMZ["DMZ (lägre förtroende)"]
        A04["Patient portal (A04)"]
        A05["Reverse proxy / WAF (A05)"]
    end

    subgraph INT["Internal Trust Boundary"]
        A06["Identity provider (A06)"]
        A08["EHR (A08)"]
        A09["Patient data repository (A09)"]
        A10["Appointment & care (A10)"]
        A12["Databases (A12)"]
        A13["Backup storage (A13)"]
        A14["Key management (A14)"]
        A15["Logging & monitoring (A15)"]
    end

    A01 --> A03
    A03 -->|F1| A04
    A04 --- A05
    A05 -->|F2| INT
    A01 -->|F10| A06
    A06 <-->|F3| A07
    A02 -->|fjärradmin| A11
    A11 -->|F4| INT
    A08 <-->|F5| A09
    A09 <-->|F6| A10
    A09 -.->|F7| A15
    A09 -.->|F8| A13
    A14 -.->|F9| A12
    A14 -.->|F9| A13
    A04 -.->|"?"| PAY
```

De streckade pilarna är flöden där vi inte vet vem som har kontrollen. Betaltjänsten har frågetecken eftersom den inte finns med i medinovas diagram.

## External Entities
- IT-leverantör (A02)  
- Microsoft 365 / Email & collaboration (A07)  
- Betaltjänst (E-009, finns inte i diagrammet; se U-018)

# Trust Boundaries – MediNova

Källa: MediNovas tillgångs- och systemdiagram (lärarens diagram, 2026-12-10), se [Diagram.md](Diagram.md). Definitionen följer workshop System Context, bild 13: en trust boundary är en gräns där förtroende eller kontrollförutsättningar förändras.

## External Trust Boundary
Området utanför MediNova med minimal kontroll. Inkluderar internet (A03), patientens enhet och betaltjänsten (E-009).  
**Kan lita på**: Ingenting före inloggning – vem som helst på internet kan låtsas vara patient. Förtroende uppstår först efter autentisering via identitetstjänsten (**A06**).  
**Kan inte lita på**: Att patientens enhet är säker eller att användaren är den som den utger sig för att vara. Kommunikation över internet kan utsättas för exempelvis MITM-attacker.  
**Kontrolleras av**: Ingen part som MediNova styr. Internet och patientens enhet ligger utanför MediNovas kontroll, och betaltjänsten styrs av sin leverantör.    
**Flöden som passerar**:  
- **F1** Internet ↔ Patient portal (A04, DMZ) – användaråtkomst  
- **F10** Users ↔ Identity provider (A06) – inloggning, MFA, tokens

## Supplier Trust Boundary (IT-leverantör + Microsoft 365)
Outsourcad drift, molntjänster och identitetshantering.  
**Kan lita på**: Microsoft 365 levererar identitetstjänster enligt avtal (antagande A-011).  
**Kan inte lita på**: Privilegierad åtkomst, loggning av patientdata, konfiguration.  
**Kontrolleras av**: Delat ansvar – IT-leverantören och Microsoft hanterar drift och infrastruktur; MediNova styr själv MFA, behörigheter, loggning och avtalskrav (preliminärt – inte verifierat).  
**Flöden som passerar**:  
- **F4** Supplier/Admin (A02 via Management network, A11) ↔ Internal network – administration. Backupåtkomst behöver verifieras (A-009).  
- **F3** Identity provider (A06) ↔ Email & collaboration (A07) – autentisering och synk. Flödet finns i diagrammet, men diagrammet placerar båda inom Internal network. Att A07 är Microsoft 365 och ligger utanför MediNovas kontroll är vår analys (A-008), inte något diagrammet visar.

## Internal Trust Boundary
Kliniska arbetsflöden, journaler och internt samarbete inom MediNova.  
**Kan lita på**: Att interna roller och behörigheter är korrekt tilldelade (antagande A-010).  
**Kan inte lita på**: Insiderhot, felaktig åtkomst mellan roller.  
**Kontrolleras av**: MediNova (interna roller).  
**Zoner som behöver hållas isär**: DMZ (lägre förtroende), Internal network (betrott) och Management network (begränsad åtkomst, högre behörighet).  
**Flöden som passerar**:  
- **F2** DMZ ↔ Internal network – applikationstrafik  
- **F4** Management network ↔ Internal network – administration

## External Entities
- IT-leverantör (A02)  
- Microsoft 365 / Email & collaboration (A07)  
- Betaltjänst (E-009, finns inte i diagrammet; se U-018)
# MediNova – Assumptions, Evidence & Unknowns Log

**Kurs:** ITSX26 – Kurs 3  
**Grupp:** Team Kossorna  
**Datum:** 2026-12-10  
**Status:** Utkast – Preparation I, uppdaterad efter workshop  
**Ägare:** Tilldelas av gruppen  
**Granskare:** Tilldelas av gruppen

## Syfte

Denna logg används för att skilja mellan vad vi vet, vad vi antar och vad vi fortfarande behöver undersöka.

- **Evidence (E):** Information som har en namngiven, granskbar källa.
- **Assumption (A):** Ett antagande som ännu inte är verifierat.
- **Unknown (U):** En informationslucka som behöver undersökas.

Klientens muntliga uppgifter är evidens för vad som har sagts, men inte automatiskt bevis för att tekniska säkerhetskontroller fungerar.

Även diagram och systembeskrivningar från workshopmaterialet används som underlag, men de ska inte automatiskt betraktas som en verifierad beskrivning av MediNovas faktiska IT-miljö.

---

## 1. Evidence – Vad vet vi?

| **ID** | **Observation** | **Källa** | **Säkerhet** | **Nästa steg** |
| ------ | --------------- | --------- | ------------ | -------------- |
| E-001 | MediNova bedriver specialistvård och har cirka 60 medarbetare. | Welcome to MediNova, slide 3; MediNova Card | Hög | Använd som organisationsunderlag |
| E-002 | MediNova har delvis outsourcad IT och begränsad intern säkerhetskapacitet. | Welcome to MediNova, slide 2–3; MediNova Card | Hög | Kartlägg ansvarsfördelning |
| E-003 | Klientrepresentanten uppgav att patienter endast kan se sina egna journaler. | Klientmöte 2026-12-07, CS-002 | Medel för uttalandet, ej tekniskt verifierat | Kontrollera behörigheterna |
| E-004 | Klientrepresentanten nämnde Microsoft och en aktör från offentlig sektor som leverantörer. | Klientmöte 2026-12-07, CS-003–004 | Medel för uttalandet, detaljer okända | Identifiera leverantörerna |
| E-005 | Personalen har använt gratisversioner av GenAI-verktyg (t.ex. ChatGPT) i cirka 3 år, okontrollerat. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Kartlägg omfattning och användning |
| E-006 | Personal har fått ett meddelande som uppmanade dem att skicka något till sin chef. Personalen var osäker på om de skulle lyda. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Ta reda på meddelandets innehåll |
| E-007 | MediNova är verksamma i Skåne, Västra Götaland och södra Stockholm, syns på 1177 och är kopplade till Försäkringskassan. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Kartlägg externa beroenden |
| E-008 | MediNova använder en patientportal och ett molnbaserat elektroniskt journalsystem (EHR). | MediNova Card | Hög för uppgifterna i underlaget | Kartlägg systemen och deras beroenden |
| E-009 | MediNova använder Microsoft 365 och har uppkopplad diagnostisk utrustning, kortbetalningar och en outsourcad IT-leverantör. | MediNova Card | Hög för uppgifterna i underlaget | Kartlägg externa beroenden och dataflöden |
| E-010 | En misstänkt Microsoft 365-inloggning upptäcktes. Senare evidens i incidentbeskrivningen visar att ett personalkonto hade komprometterats. | MediNova Card – Incident | Hög för incidentbeskrivningen | Undersök inloggningen och intrångsförloppet |
| E-011 | Misstänkt aktivitet förekom i det komprometterade personalkontots brevlåda. | MediNova Card – Incident | Hög för incidentbeskrivningen | Undersök brevlådeaktiviteten |
| E-012 | Det finns misstanke om att angriparen kan ha fått åtkomst till patientdokument. Omfattningen av eventuell exponering är initialt okänd. | MediNova Card – Incident | Hög för att misstanken anges i scenariot, åtkomsten är inte verifierad | Undersök åtkomst och eventuell dataexponering |
| E-013 | Ett referensdiagram beskriver exempel på MediNovas tillgångar, dataflöden och trust boundaries för STRIDE-analys. | Asset Diagram – for STRIDE Analysis | Hög för diagrammets innehåll, ej verifierad faktisk arkitektur | Jämför diagrammet med faktisk systemmiljö |

### Förtydligande om systemdiagrammet

Diagrammet innehåller följande exempel på tillgångar:

- A01 – Patients (users).
- A02 – Supplier staff (IT provider).
- A03 – Internet.
- A04 – Patient portal.
- A05 – Reverse proxy / WAF.
- A06 – Identity provider (AD/Entra ID).
- A07 – Email & collaboration.
- A08 – Electronic health records (EHR).
- A09 – Patient data repository.
- A10 – Appointment & care services.
- A11 – Admin systems.
- A12 – Databases.
- A13 – Backup storage.
- A14 – Key management (KMS/HSM).
- A15 – Logging & monitoring (SIEM).
- A16 – Organisation (people, processes and policies).

Diagrammet innehåller även tio exempel på dataflöden:

| **ID** | **Dataflöde** |
| ------ | ------------- |
| F1 | Internet ↔ Patient portal (user access) |
| F2 | DMZ ↔ Internal network (application traffic) |
| F3 | Identity provider ↔ Email (authentication, sync) |
| F4 | Supplier/Admin ↔ Internal network (management) |
| F5 | EHR ↔ Patient data repository (read/write patient data) |
| F6 | Repository ↔ Appointment services (patient & booking data) |
| F7 | Internal systems ↔ Logging & monitoring (logs, events) |
| F8 | Internal systems ↔ Backup storage (backup/restore data) |
| F9 | Key management ↔ Databases/Backups (encryption keys) |
| F10 | Users ↔ Identity provider (login, MFA, tokens) |

Diagrammet visar även tre typer av trust boundaries: extern miljö, internt nätverk och management network, samt en organisatorisk gräns för människor, processer och policyer.

**Källkritik:** Diagrammet är ett referensunderlag för analys och visar exempel på tillgångar och dataflöden. Det bevisar inte att samtliga komponenter, tjänster eller säkerhetskontroller faktiskt finns i MediNovas produktionsmiljö. Dessa behöver verifieras.

---

## 2. Assumptions – Vad antar vi?

| **ID** | **Antagande** | **Grund** | **Säkerhet** | **Konsekvens om fel** | **Verifiering** |
| ------ | ------------- | --------- | ------------ | ---------------------- | --------------- |
| A-001 | Journalsystemet kan vara en av verksamhetens mest kritiska tjänster. | Preliminär bedömning utifrån verksamheten | Låg | Felaktig prioritering av tillgångar | Fråga verksamhetsansvarig |
| A-002 | Den externa IT-leverantören kan ha administrativa behörigheter. | Delvis outsourcad IT | Låg | Felaktig bild av ansvar och åtkomst | Begär avtal och behörighetsbeskrivning |
| A-003 | IT-leverantörens påstående att systemen är säkra stämmer. | Kundens initiala uttalande | Låg | Falsk trygghet, oupptäckta sårbarheter | Begär säkerhetsdokumentation och granska kontroller |
| A-004 | Meddelandet till personalen var ett phishingförsök. | Beskrivning av meddelandet | Medel | Felaktig bild av hotbilden | Granska meddelandet (avsändare, innehåll) |
| A-005 | Komponenterna och dataflödena i STRIDE-diagrammet motsvarar MediNovas faktiska IT-miljö. | Asset Diagram – for STRIDE Analysis | Låg | Felaktig systemmodell och säkerhetsanalys | Jämför diagrammet med faktisk system- och nätverksdokumentation |
| A-006 | MediNova använder AD/Entra ID som identitetsleverantör för autentisering och behörighetshantering. | Referensdiagrammet visar AD/Entra ID | Låg | Felaktig bild av autentisering och åtkomstkontroll | Kontrollera identitetslösning och konfiguration |
| A-007 | MediNova har en SIEM- eller annan central loggningslösning som samlar in loggar från interna system. | Referensdiagrammet visar Logging & Monitoring (SIEM) | Låg | Bristande förståelse av detekteringsförmåga | Kontrollera loggplattform, loggkällor och övervakning |
| A-008 | Email & collaboration (A07) är Microsoft 365 och drivs utanför MediNovas nät, trots att diagrammet visar den i Internal network. | E-009, diagrammet (F3) | Medel | Supplier-gränsen hamnar fel | Kontrollera hur e-post och samarbete driftas |
| A-009 | IT-leverantören har åtkomst till backup via F4. | Diagrammet (F4, A13) | Låg | Leverantörens åtkomst underskattas | Begär behörighetsbeskrivning för backup |
| A-010 | Interna roller och behörigheter är korrekt tilldelade. | Ingen evidens | Låg | Felaktig åtkomst mellan roller missas | Granska behörighetsmatris och rollfördelning |
| A-011 | Microsoft 365 levererar identitetstjänster enligt avtal/SLA. | E-009 | Låg | Felaktig bild av tillgänglighet och ansvar | Begär avtal och SLA |

**Status:** Samtliga antaganden är öppna och behöver verifieras.

### Verifieringsplan A-002

**Antagande:** Den externa IT-leverantören kan ha administrativa behörigheter.

| **Steg** | **Vad** | **Från vem / hur** |
| -------- | ------- | ----------------- |
| 1 | Begär dokumentation om administrativa behörigheter (avtal, behörighetsbeskrivning). | MediNovas IT-ansvarig, i andra hand IT-leverantören |
| 2 | Kontrollera i dokumentationen om leverantören har adminbehörighet och i så fall vilka konton/personer. | Granskning av dokumenten |
| 3 | Testa/kontrollera i systemet att behörigheterna stämmer med dokumentationen. | Behörighetsgranskning i systemet |

**Verifierat om:** Dokumentation och systemkontroll visar att leverantören har administrativa behörigheter.

**Avfärdat om:** Dokumentation och systemkontroll visar att leverantören saknar administrativa behörigheter.

**Källkritik:** Uppgifter från klientens säljrepresentant räcker inte som evidens för tekniska behörigheter.

### Förtydligande om A-004

Det tidigare meddelandet till personalen och den senare beskrivna Microsoft 365-incidenten ska hållas åtskilda tills det finns evidens som visar ett samband.

Att ett personalkonto har komprometterats bevisar inte att det tidigare meddelandet var orsaken till intrånget.

---

## 3. Unknowns – Vad behöver vi veta?

| **ID** | **Informationslucka** | **Koppling** | **Prioritet** | **Nästa steg** |
| ------ | --------------------- | ------------ | ------------- | -------------- |
| U-001 | Var lagras patientinformationen och vilka har tillgång till den? | Q01 | Hög | Fråga IT-ansvarig och begär dokumentation |
| U-002 | Vilka digitala tjänster är nödvändiga för att bedriva vård? | Q02 | Hög | Fråga verksamhetsansvarig |
| U-003 | Hur är nätverket uppbyggt? Referensdiagram finns, men den faktiska nätverksarkitekturen är inte verifierad. | Q03, E-013 | Hög | Begär nätverks- och systemöversikt |
| U-004 | Vilka delar av IT-miljön sköter den externa IT-leverantören? | Q04 | Normal | Begär ansvarsfördelning och avtal |
| U-005 | Hur skyddas information vid överföring till patientjournalen, exempelvis med TLS? | Q05 | Normal | Begär dataflödes- och teknisk dokumentation |
| U-006 | Hur upptäcker och hanterar MediNova säkerhetsincidenter idag? | Q06 | Normal | Fråga säkerhetsansvarig |
| U-007 | Vilka patientrelaterade lagar och krav avses och hur följs de? | CS-001 | Normal | Granska officiella rättskällor och rutiner |
| U-008 | Vilken data har matats in i GenAI-verktyg? Har patientdata eller annan känslig information förekommit? | E-005 | Hög | Intervjua personal och undersök tillgängliga loggar |
| U-009 | Vad bad meddelandet till personalen exakt om? | E-006, A-004 | Normal | Begär kopia av meddelandet |
| U-010 | Kan nätverket se och stoppa data som skickas till AI-tjänster (brandvägg, övervakning)? | E-005, U-003 | Normal | Fråga IT-ansvarig/IT-leverantören |
| U-011 | Vilka roller har behörighet att skapa, ändra och avboka patienttider i MediNovas bokningssystem? | Systemdiagram – antagen ombokning av läkare och administrativ personal | Normal | Begär behörighetsbeskrivning och fråga verksamhetsansvarig |
| U-012 | Hur kunde det komprometterade Microsoft 365-kontot få obehörig åtkomst? | E-010 | Hög | Granska inloggningsloggar, autentiseringsmetoder och MFA |
| U-013 | Vilka åtgärder har utförts i det komprometterade kontots brevlåda? | E-011 | Hög | Granska audit logs, vidarebefordringsregler och meddelandeaktivitet |
| U-014 | Har angriparen faktiskt öppnat, laddat ned eller på annat sätt fått åtkomst till patientdokument? | E-012 | Hög | Granska åtkomstloggar och dokumentaktivitet |
| U-015 | Vilka patientdokument och vilken mängd information kan ha exponerats? | E-012, U-014 | Hög | Identifiera berörda dokument och eventuell patientinformation |
| U-016 | Vilka säkerhetskontroller och övervakningsfunktioner finns i Microsoft 365? | E-009, E-010 | Hög | Begär säkerhetskonfiguration och granskningsloggar |
| U-017 | Hur är den uppkopplade diagnostiska utrustningen ansluten och skyddad? | E-009 | Normal | Begär systemöversikt och dokumentation från IT-ansvarig |
| U-018 | Vilken extern betalningsleverantör används och vilken information överförs? | E-009 | Normal | Identifiera betalningsleverantören och dataflödet |
| U-019 | Hur fungerar dataflödet mellan patientportalen, identitetstjänsten och journalsystemet? | E-008, E-013 | Hög | Verifiera autentisering, auktorisering och dataöverföring |
| U-020 | Vilka loggar finns tillgängliga för att utreda incidenten och hur länge sparas de? | E-010, E-011, E-012 | Hög | Kontrollera loggkällor, lagring och retention |
| U-021 | Finns samtliga komponenter som visas i referensdiagrammet i MediNovas faktiska IT-miljö? | E-013, A-005 | Normal | Jämför diagrammet med faktisk system- och nätverksdokumentation |
| U-022 | Vilka externa beroenden är verksamhetskritiska och vad händer om de blir otillgängliga? | E-004, E-007, E-009 | Normal | Kartlägg leverantörer, tjänster och beroenden |
| U-023 | Vilken data kan IT-leverantören se eller ändra vid privilegierad åtkomst? | A-002, U-004 | Hög | Begär behörighetsbeskrivning och loggar över leverantörsåtkomst |

**Status:** Samtliga informationsluckor är öppna.

### Förtydligande om incidentrelaterade Unknowns

U-012 till U-020 har lagts till utifrån den nya incidentbeskrivningen och MediNova-kortet.

Det är viktigt att skilja mellan:

- **Bekräftad kompromettering:** Personalkontot har komprometterats enligt incidentbeskrivningen.
- **Misstänkt aktivitet:** Ovanlig aktivitet har förekommit i brevlådan.
- **Möjlig dataexponering:** Angriparen kan ha fått åtkomst till patientdokument.
- **Okänd omfattning:** Det är ännu inte fastställt vilka dokument eller vilken mängd information som kan ha exponerats.

Vi ska därför inte påstå att patientdata har läckt ut innan detta har undersökts.

---

## 4. Uppföljning och ansvar

Ägare och eventuella deadlines behöver bestämmas av gruppen.

Varje öppen post ska ha en ansvarig person och ett tydligt nästa steg. Ägaren ansvarar för att samla in information och dokumentera resultatet. Granskaren kontrollerar att underlaget är tillräckligt och att slutsatsen är rimlig.

**Statusvärden:**

- Open – Ej hanterad.
- In progress – Undersökning pågår.
- Verified – Verifierad.
- Rejected – Avfärdad.
- Closed – Hanterad och dokumenterad.

När en post får ny information uppdateras status, källa och relaterade dokument.

Tidigare poster ska inte raderas.

Om ett antagande verifieras eller avfärdas ska det framgå vilken evidens som ligger bakom beslutet. Om en informationslucka besvaras ska svaret dokumenteras med källa.

---

## 5. Veckovis granskning

- [ ] Har ny evidens tillkommit?
- [ ] Har något antagande verifierats eller avfärdats?
- [ ] Har någon informationslucka blivit besvarad?
- [ ] Behöver Living Document uppdateras?
- [ ] Har varje öppen post en ägare och ett nästa steg?
- [ ] Har nya system, tillgångar eller dataflöden identifierats?
- [ ] Har nya externa beroenden eller trust boundaries identifierats?
- [ ] Har incidentrelaterad information uppdaterats?
- [ ] Har slutsatserna skilts från obekräftade uppgifter?

---

## 6. Koppling till Living Document

Se `medinova-living-document.md`, avsnitt 3 och 4.

Denna logg är den detaljerade arbetsloggen. Living Document innehåller den övergripande säkerhetsbedömningen.

När ny evidens, nya antaganden eller besvarade informationsluckor påverkar den övergripande säkerhetsbedömningen ska även Living Document uppdateras.

Systemmodellen och dataflödesdiagrammet ska också hållas uppdaterade så att de överensstämmer med den senaste verifierade informationen.

---

**Dokumenthistorik**

| **Datum** | **Ändring** |
| --------- | ----------- |
| 2026-12-07 | Ursprunglig A/E/U-logg skapad. |
| 2026-12-10 | Nya uppgifter från MediNova Card, STRIDE Asset Diagram och workshopmaterialet införda. Nya incidentrelaterade informationsluckor tillagda. Befintliga poster och ID:n bevarade. |
| 2026-12-11 | Trust boundaries utifrån diagrammet: A-008–A-011 och U-023 tillagda. Befintliga poster och ID:n bevarade. |

# MediNova – Assumptions, Evidence & Unknowns Log

**Kurs:** ITSX26 – Kurs 3  
**Grupp:** Team Kossorna  
**Datum:** 2026-12-07  
**Status:** Utkast – Preparation I  
**Ägare:** Tilldelas av gruppen  
**Granskare:** Tilldelas av gruppen

## Syfte

Denna logg används för att skilja mellan vad vi vet, vad vi antar och vad vi fortfarande behöver undersöka.

- **Evidence (E):** Information som har en namngiven, granskbar källa.
- **Assumption (A):** Ett antagande som ännu inte är verifierat.
- **Unknown (U):** En informationslucka som behöver undersökas.

Klientens muntliga uppgifter är evidens för vad som har sagts, men inte automatiskt bevis för att tekniska säkerhetskontroller fungerar.

## 1. Evidence – Vad vet vi?

| ID | Observation | Källa | Säkerhet | Nästa steg |
|---|---|---|---|---|
| E-001 | MediNova bedriver specialistvård och har cirka 60 medarbetare. | Welcome to MediNova, slide 3 | Hög | Använd som organisationsunderlag |
| E-002 | MediNova har delvis outsourcad IT och begränsad intern säkerhetskapacitet. | Welcome to MediNova, slide 2–3 | Hög | Kartlägg ansvarsfördelning |
| E-003 | Klientrepresentanten uppgav att patienter endast kan se sina egna journaler. | Klientmöte 2026-12-07, CS-002 | Medel för uttalandet, ej tekniskt verifierat | Kontrollera behörigheterna |
| E-004 | Klientrepresentanten nämnde Microsoft och en aktör från offentlig sektor som leverantörer. | Klientmöte 2026-12-07, CS-003–004 | Medel för uttalandet, detaljer okända | Identifiera leverantörerna |
| E-005 | Personalen har använt gratisversioner av GenAI-verktyg (t.ex. ChatGPT) i cirka 3 år, okontrollerat. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Kartlägg omfattning och användning |
| E-006 | Personal har fått ett meddelande som uppmanade dem att skicka något till sin chef. Personalen var osäker på om de skulle lyda. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Ta reda på meddelandets innehåll |
| E-007 | MediNova är verksamma i Skåne, Västra Götaland och södra Stockholm, syns på 1177 och är kopplade till Försäkringskassan. | Klientrepresentant, workshop 2026-12-09 | Medel för uttalandet | Kartlägg externa beroenden |

## 2. Assumptions – Vad antar vi?

| ID | Antagande | Grund | Säkerhet | Konsekvens om fel | Verifiering |
|---|---|---|---|---|---|
| A-001 | Journalsystemet kan vara en av verksamhetens mest kritiska tjänster. | Preliminär bedömning utifrån verksamheten | Låg | Felaktig prioritering av tillgångar | Fråga verksamhetsansvarig |
| A-002 | Den externa IT-leverantören kan ha administrativa behörigheter. | Delvis outsourcad IT | Låg | Felaktig bild av ansvar och åtkomst | Begär avtal och behörighetsbeskrivning |
| A-003 | IT-leverantörens påstående att systemen är säkra stämmer. | Kundens initiala uttalande | Låg | Falsk trygghet, oupptäckta sårbarheter | Begär säkerhetsdokumentation och granska kontroller |
| A-004 | Meddelandet till personalen var ett phishingförsök. | Beskrivning av meddelandet | Medel | Felaktig bild av hotbilden | Granska meddelandet (avsändare, innehåll) |

**Status:** Båda antagandena är öppna och behöver verifieras.

### Verifieringsplan A-002

**Antagande:** Den externa IT-leverantören kan ha administrativa behörigheter.

| Steg | Vad | Från vem / hur |
|---|---|---|
| 1 | Begär dokumentation om administrativa behörigheter (avtal, behörighetsbeskrivning) | MediNovas IT-ansvarig, i andra hand IT-leverantören |
| 2 | Kontrollera i dokumentationen om leverantören har adminbehörighet och i så fall vilka konton/personer | Granskning av dokumenten |
| 3 | Testa/kontrollera i systemet att behörigheterna stämmer med dokumentationen | Behörighetsgranskning i systemet |

**Verifierat om:** dokumentation och systemkontroll visar att leverantören har administrativa behörigheter.
**Avfärdat om:** dokumentation och systemkontroll visar att leverantören saknar administrativa behörigheter.

**Källkritik:** Uppgifter från klientens säljrepresentant räcker inte som evidens för tekniska behörigheter.

## 3. Unknowns – Vad behöver vi veta?

| ID | Informationslucka | Koppling | Prioritet | Nästa steg |
|---|---|---|---|---|
| U-001 | Var lagras patientinformationen och vilka har tillgång till den? | Q01 | Hög | Fråga IT-ansvarig och begär dokumentation |
| U-002 | Vilka digitala tjänster är nödvändiga för att bedriva vård? | Q02 | Hög | Fråga verksamhetsansvarig |
| U-003 | Hur är nätverket uppbyggt? | Q03 | Hög | Begär nätverks- och systemöversikt |
| U-004 | Vilka delar av IT-miljön sköter den externa IT-leverantören? | Q04 | Normal | Begär ansvarsfördelning och avtal |
| U-005 | Hur skyddas information vid överföring till patientjournalen, exempelvis med TLS? | Q05 | Normal | Begär dataflödes- och teknisk dokumentation |
| U-006 | Hur upptäcker och hanterar MediNova säkerhetsincidenter idag? | Q06 | Normal | Fråga säkerhetsansvarig |
| U-007 | Vilka patientrelaterade lagar och krav avses och hur följs de? | CS-001 | Normal | Granska officiella rättskällor och rutiner |
| U-008 | Vilken data, även patientdata, har matats in i GenAI-verktyg? Möjligt brott mot patientdatalagen. | E-005 | Hög | Intervjua personal, granska loggar |
| U-009 | Vad bad meddelandet exakt om? | E-006, A-004 | Normal | Begär kopia av meddelandet |
| U-010 | Kan nätverket se och stoppa data som skickas till AI-tjänster (brandvägg, övervakning)? | E-005, U-003 | Normal | Fråga IT-ansvarig/IT-leverantören |
| U-011 | Vilka roller har behörighet att skapa, ändra och avboka patienttider i MediNovas bokningssystem? | Systemdiagram – antagen ombokning av läkare och administrativ personal | Normal | Begär behörighetsbeskrivning och fråga verksamhetsansvarig |


**Status:** Samtliga informationsluckor är öppna.

## 4. Uppföljning och ansvar

Ägare och eventuella deadlines behöver bestämmas av gruppen.

Statusvärden:
- Open – Ej hanterad
- In progress – Undersökning pågår
- Verified – Verifierad
- Rejected – Avfärdad
- Closed – Hanterad och dokumenterad

När en post får ny information uppdateras status, källa och relaterade dokument.

Tidigare poster ska inte raderas.

## 5. Veckovis granskning

- [ ] Har ny evidens tillkommit?
- [ ] Har något antagande verifierats eller avfärdats?
- [ ] Har någon informationslucka blivit besvarad?
- [ ] Behöver Living Document uppdateras?
- [ ] Har varje öppen post en ägare och ett nästa steg?

## 6. Koppling till Living Document

Se `medinova-living-document.md`, avsnitt 3 och 4.

Denna logg är den detaljerade arbetsloggen. Living Document innehåller den övergripande säkerhetsbedömningen.


# MediNova – Living Document

**Kurs:** ITSX26 · Kurs 3 – Grundläggande IT-säkerhet och Threat Modelling  
**Grupp:** Team Kossorna  
**Datum:** 2026-12-10  
**Status:** Utkast – Preparation I, uppdaterat efter workshop  
**Ägare/granskare:** Bestäms av gruppen

Detta är gruppens levande säkerhetsbedömning. Dokumentet uppdateras efterhand. Klientuttalanden, antaganden och informationsluckor ska hållas isär; tekniska detaljer får inte gissas fram.

## 1. Organisation Overview

### 1.1 Verksamhet

MediNova är en fiktiv svensk specialistvårdgivare med cirka 60 medarbetare. Verksamheten omfattar patientkontakt, journalhantering, diagnostik och administration och är beroende av fungerande digitala tjänster.

Kända tjänster och beroenden i kursens klientbriefing är patientportal, elektroniska patientjournaler, uppkopplad diagnostikutrustning, Microsoft 365, betaltjänster och delvis outsourcad IT. Den interna säkerhetskapaciteten är begränsad.

IT-driften sköts delvis av en extern leverantör. Det är ännu inte klarlagt exakt vilka system, tjänster och administrativa uppgifter som leverantören ansvarar för.

Vårt uppdrag: Att hjälpa MediNovas ledning förstå säkerhetsläget innan vi rekommenderar säkerhetsåtgärder.

**Källa:** Welcome to MediNova, bild 2–3, 2026-12-07.

### 1.2 Verksamhetstjänster och intressenter – preliminärt

| Verksamhetsområde | Kända kopplingar | Möjliga intressenter |
|---|---|---|
| Patientkontakt | Patientportal | Patienter och personal |
| Journalhantering | Elektroniska patientjournaler | Patienter och vårdpersonal |
| Diagnostik | Uppkopplad diagnostikutrustning | Patienter och vårdpersonal |
| Administration | Microsoft 365 och betaltjänster | Administrativ personal, ledning och leverantörer |

Intressenterna och ansvarsfördelningen behöver bekräftas. Tabellen är inte en verifierad systemarkitektur.
Intressenterna och ansvarsfördelningen behöver bekräftas. Tabellen är **inte** en verifierad systemarkitektur.

### 1.3 Kritiska tillgångar

#### Tillgångar enligt MediNovas tillgångsdiagram (2026-12-10)

Listan bygger på MediNovas officiella tillgångs- och systemdiagram (se avsnitt 2.3). ID:n följer diagrammet och ska inte förväxlas med antaganden i A/E/U-loggen.

| Tillgång-ID | Tillgång | Förklaring |
|---|---|---|
| A01 | Patienter | Personer som använder MediNovas tjänster |
| A02 | Leverantörspersonal | Extern IT-leverantör |
| A03 | Internet | Opålitligt nätverk |
| A04 | Patientportal | Webbapplikation |
| A05 | Omvänd proxy / WAF | Skyddar webbtrafiken in till portalen |
| A06 | Identitetstjänst | Autentisering och behörighet |
| A07 | E-post och samarbetsverktyg | Kommunikation internt och externt |
| A08 | Elektroniska patientjournaler | EHR |
| A09 | Patientdatalager | Patientinformation |
| A10 | Bokning och vårdtjänster | Tidsbokning och vårdflöden |
| A11 | Administrationssystem | T.ex. fjärrhantering och övervakning (RMM) |
| A12 | Databaser | Lagring av verksamhetsdata |
| A13 | Säkerhetskopiering och återställning | Kontinuitet i verksamheten |
| A14 | Nyckelhantering | Krypteringsnycklar |
| A15 | Loggning och övervakning | SIEM |
| A16 | MediNova-organisationen | Personer, processer och policyer |

**Koppling till tidigare tillgångar (nedan):**
- Microsoft 365 ingår i A07.
- Diagnostiksystem och provsvar ingår i A08 och A09.
- Försäkringskassan (regelverk och efterlevnad) ingår i A16.
- IT-infrastruktur och nätverk motsvaras av zonerna *Internal network* (bl.a. A12) och *Management network* (A11) i diagrammet.
- Betaltjänster finns inte i diagrammet och tas upp i A/E/U-loggen.

#### Tidigare prioritering (före tillgångsdiagrammet)

Vi har identifierat fem viktiga tillgångar hos MediNova och rangordnat dem utifrån deras betydelse för verksamheten och patientsäkerheten.

| Prioritet | Kritisk tillgång | Motivering |
|---|---|---|
| 1-Hög | Patientjournaler och medicinska data | Kritiska för patientsäkerheten. Felaktig, läckt eller otillgänglig information kan påverka vården direkt. |
| 2-Hög | Diagnostiksystem och provsvar | Felaktiga eller otillgängliga provsvar kan påverka medicinska beslut och försena vården. |
| 3-Hög | Patientportal och bokningssystem | Viktiga för patientkontakt, tidsbokningar och tillgång till vårdtjänster. |
| 4-Medel | IT-infrastruktur, nätverk och Microsoft 365 | Viktiga för kommunikation, drift och åtkomst till verksamhetens system. Ett komprometterat konto kan även innebära risk för information som hanteras via e-post och andra tjänster. |
| 5-Låg | Betaltjänster och Försäkringskassan | Viktiga för betalningar, intyg och administration, men bedöms ha lägre direkt påverkan på vården vid kortare avbrott. |

#### CIA-bedömning

| Tillgång | Konfidentialitet | Riktighet | Tillgänglighet |
|---|---|---|---|
| Patientjournaler och medicinska data | Hög | Hög | Hög |
| Diagnostiksystem och provsvar | Hög | Hög | Hög |
| Patientportal och bokningssystem | Hög | Hög | Hög |
| IT-infrastruktur, nätverk och Microsoft 365 | Hög | Hög | Hög |
| Betaltjänster och Försäkringskassan | Hög | Hög | Låg* |

*Låg tillgänglighetsprioritet avser ett kortare avbrott, inte låga säkerhetskrav. Tjänsterna kan hantera känsliga personuppgifter och betalningsinformation.*

#### Slutsats

Vi prioriterar patientjournaler, diagnostiksystem och patientportal högst eftersom dessa har störst direkt betydelse för patientsäkerheten.

Betaltjänster och kontakten med Försäkringskassan bedöms ha lägre omedelbar påverkan vid kortare avbrott, men är fortfarande viktiga för verksamheten.

Prioriteringen är preliminär och behöver verifieras med MediNova.

### 1.4 Konsekvenser och skydd för kritiska tillgångar

| Kritisk tillgång | Exempel om något händer | Vad behöver vi kontrollera? |
|---|---|---|
| Patientjournaler och medicinska data | Obehöriga får tillgång till patientinformation eller journalerna blir otillgängliga. | Behörighetskontroller, åtkomstloggar, säkerhetskopiering och återställning. |
| Diagnostiksystem och provsvar | Provsvar ändras felaktigt eller går inte att komma åt. | Spårbarhet, kontroll av riktighet och reservrutiner. |
| Patientportal och bokningssystem | Portalen slutar fungera och patienter kan inte boka tider eller kontakta vården. | Säker inloggning, alternativa bokningsrutiner och återställning. |
| IT-infrastruktur, nätverk och Microsoft 365 | Ett användarkonto kapas eller viktiga system blir otillgängliga. Ett komprometterat konto kan även innebära risk för åtkomst till information i brevlådan eller andra tjänster. | Åtkomstkontroller, övervakning, loggning och incidenthantering. |
| Betaltjänster och Försäkringskassan | Betalningar eller intyg kan inte hanteras. | Skydd av personuppgifter, reservrutiner och uppföljning. |

**Bedömning:**

Exemplen beskriver möjliga konsekvenser, inte bekräftade incidenter hos MediNova.

Team Kossorna behöver undersöka vilka säkerhetskontroller och reservrutiner som redan finns och om de har testats.

Den externa IT-leverantörens påstående om att systemen är säkra behöver verifieras innan vi kan dra slutsatser.

### 1.5 Roll- och ansvarsmatris – preliminär

| Tillgång / risk | SOC | InfoSec Officer | GRC | Advisor |
|---|---|---|---|---|
| Patientjournaler och medicinska data | Upptäcker obehörig åtkomst | Ansvarar | Kontrollerar efterlevnad (patientdatalagen) | Föreslår åtgärder till ledningen |
| Diagnostiksystem och provsvar | Upptäcker avvikelser | Ansvarar | Kontrollerar spårbarhet och riktighet | Föreslår åtgärder till ledningen |
| Patientportal och bokningssystem | Upptäcker incidenter och avbrott | Ansvarar | Kontrollerar rutiner (vårdgarantin) | Föreslår åtgärder till ledningen |
| GenAI-användning och extern IT-leverantör | Övervakar datatrafik ut från nätverket | Äger AI-policyn för hela organisationen | Kartlägger nuläget | Ger råd till ledningen (policy, leverantörskrav) |

Matrisen är preliminär och bygger på rollerna i workshopens jobbannonser (workshop 2026-12-09).

## 2. System Overview

### 2.1 Vad vi vet

Klientbriefingen nämner följande system och beroenden:

| System eller beroende | Känd information |
|---|---|
| Patientportal | Används för patientkontakt. |
| Elektroniska patientjournaler | Används för journalhantering. |
| Diagnostikutrustning | Uppkopplad diagnostikutrustning används i verksamheten. |
| Microsoft 365 | Används av organisationen. |
| Betaltjänster | Ingår i verksamhetens digitala beroenden. |
| Extern IT-leverantör | Sköter delar av IT-driften. |

Detta beskriver kända delar av verksamhetens IT-miljö, men inte hur systemen är tekniskt uppbyggda eller sammankopplade.

### 2.2 Vad vi inte vet

Vi saknar verifierad information om:

- Systemens placering och integrationer.
- Var patientdata lagras.
- Hur autentisering och auktorisering fungerar.
- Vilka behörigheter leverantörerna har.
- Hur patientportalen kommunicerar med journalsystemet.
- Vilka loggar som finns för Microsoft 365 och hur länge de sparas.
- Hur diagnostikutrustningen är ansluten till övriga system.
- Vilka externa tjänster som är kritiska för verksamheten.

Dessa informationsluckor dokumenteras även i vår A/E/U-logg.

### 2.3 Diagram och dataflöden

Gruppen ska ta fram en redigerbar systemkontextmodell som visar hur MediNovas system och dataflöden stödjer verksamhetens tjänster.

Modellen ska innehålla:

- Externa aktörer och externa tjänster.
- Centrala system och processer.
- Datalager och känslig information.
- Riktade och namngivna dataflöden.
- Trust boundaries.
- Kritiska externa beroenden.
- En legend som förklarar diagrammets symboler.

Minst två viktiga dataflöden ska namnges och kunna följas i modellen.

För varje viktigt dataflöde ska vi försöka identifiera:

- Vem eller vad som initierar flödet.
- Vilken information som överförs.
- Var informationen behandlas eller lagras.
- Vilken identitet och behörighet som används.
- Vilka trust boundaries som passeras.
- Vilka externa beroenden som påverkar flödet.

Patientens åtkomst till information via patientportalen och användarens inloggning i Microsoft 365 är möjliga flöden att undersöka. De faktiska tekniska detaljerna behöver dock bekräftas.

Okända komponenter ska markeras som okända i diagrammet i stället för att fyllas i med antaganden.

**Diagram (uppdaterat 2026-12-10):** MediNovas tillgångs- och systemdiagram (källa: lärarens diagram) visar tillgångarna A01–A16, flödena F1–F10 och zonerna Users (external), DMZ, Internal network, Management network och Organisation. Tillgångarna beskrivs i avsnitt 1.3 och trust boundaries i avsnitt 2.4. Vårt tidigare utkast finns kvar som historik i samma fil.

Se diagrammet här: [Diagram.md](../Diagram-Medinova/Diagram.md)

### 2.4 Trust boundaries och externa beroenden

#### Gäller nu (uppdaterad 2026-12-11, utifrån MediNovas tillgångs- och systemdiagram)

Utifrån MediNovas tillgångs- och systemdiagram har vi identifierat tre trust boundaries:

- **External** – Internet → DMZ (F1) och Users → Identity provider (F10). Förtroende uppstår först efter autentisering (A06).
- **Supplier** – IT-leverantör (A02) via Management network (F4) och Microsoft 365 (A07, F3). Delat ansvar.
- **Internal** – zonerna DMZ, Internal och Management ska hållas isär. Flöden: F2, F4.

Kända externa beroenden: IT-leverantör (A02), Microsoft 365 (A07) och betaltjänst (E-009).

Fullständig beskrivning: [Trust-boundaries.md](../Diagram-Medinova/Trust-boundaries.md). Antaganden och okända punkter finns i A/E/U-loggen.

---

#### Historik: tidigare utkast (workshop, före MediNovas diagram)

*Ersatt av texten ovan. Sparas för att visa hur analysen utvecklats.*

En trust boundary är en analytisk gräns där förtroende eller kontrollförutsättningar förändras. Den behöver inte sammanfalla med en fysisk nätverksgräns.

I vår modell utgår vi från tre typer av trust boundaries som tas upp i workshopen:

| Typ | Exempel på koppling till MediNova | Vad behöver undersökas? |
|---|---|---|
| External | Internet, patienters enheter och betaltjänster. | Vilken information passerar gränsen och hur skyddas den? |
| Supplier | Outsourcad IT-drift och eventuell privilegierad leverantörsåtkomst. | Vem kontrollerar identitet, konfiguration och loggar? |
| Internal | Interna vårdflöden, journaler och samarbete. | Vilka interna system, zoner och roller behöver skiljas åt? |

Detta är analytiska gränser i vår modell, inte bekräftade nätverksgränser eller en verifierad beskrivning av MediNovas arkitektur.

De externa beroenden vi känner till är betaltjänster och den externa IT-leverantören. Vilka andra externa beroenden som är kritiska behöver undersökas.

## 3. Klientmöte 2026-12-07

### 3.1 Klientfrågor och prioriteringar

Följande sex frågor är de frågor som gruppen uppgav att de faktiskt tog med till klientmötet. Tre prioriterades. Frågorna har språkligt förtydligats utan att ändra deras innebörd.

| ID | Klientfråga | Varför behöver vi svaret? | Prioritet |
|---|---|---|---|
| Q01 | Var lagras patientinformationen och vilka har tillgång till den? | För att förstå hur känsliga uppgifter lagras och skyddas. | Hög – prioriterad |
| Q02 | Vilka digitala tjänster behövs för att ni ska kunna bedriva vård? | För att förstå vad som är väsentligt för verksamheten och vad som behöver prioriteras. | Hög – prioriterad |
| Q03 | Hur är nätverket uppbyggt? | För att kunna identifiera möjliga sårbarheter och förstå hur system hänger ihop. | Hög – prioriterad |
| Q04 | Vilka delar av verksamhetens IT sköter den externa IT-leverantören? | För att förstå vilka delar av IT-miljön leverantören ansvarar för och hanterar. | Normal |
| Q05 | Hur transporteras informationen till patientjournalen, exempelvis i klartext eller med TLS? | För att förstå vilket skydd informationen har under överföringen. | Normal |
| Q06 | Hur upptäcker och hanterar ni säkerhetsincidenter idag? | För att förstå den nuvarande säkerhets- och incidenthanteringskapaciteten. | Normal |

**Prioriterade frågor:** Q01, Q02 och Q03.  
**Frågeansvariga:** Inte dokumenterade ännu.

### 3.2 Klientens svar och verifieringsbehov

Klientrepresentanten arbetade inom sälj. Nedanstående är de uppgifter som noterades; de är inte tekniskt verifierade. Anteckningarna räcker inte för att säkert koppla varje svar till en viss fråga.

| ID | Klientuttalande | Vad behöver verifieras? |
|---|---|---|
| CS-001 | MediNova följer enligt representanten ”standardlagar för patienter”. | Vilka regelverk avses och hur verifieras efterlevnad? |
| CS-002 | Patienter kan enligt representanten bara se sina egna journaler. | Hur fungerar autentisering och auktorisering, och finns verifierbara åtkomstkontroller? |
| CS-003 | Microsoft uppgavs som leverantör. | Vilka tjänster och ansvarsområden avses? |
| CS-004 | En leverantör från ”offentliga sektorn” nämndes. | Vilken aktör och vilka tjänster avses? |

**Källkritisk bedömning:**

Svaren ger vissa upplysningar men flera tekniska frågor kvarstår. Ett klientuttalande är evidens för vad som sades, inte ett bevis för att tekniska skydd är implementerade eller fungerar.

**Nästa steg:**

Dokumentera eventuella ytterligare svar i efterhand med källa. För in kvarstående informationsluckor i A/E/U-loggen, utse ansvarig och ange hur varje fråga kan verifieras.

## 4. Assumptions, Evidence & Unknowns (A/E/U)

Vi dokumenterar fakta, antaganden och informationsluckor i vår separata A/E/U-logg.

Loggen innehåller källor, verifieringsbehov, prioriteringar och nästa steg.

Se vår A/E/U-logg.

Loggen uppdateras när vi får ny information från MediNova.

Viktiga förändringar och slutsatser förs sedan in i Living Document.

## 5. Threat Analysis

Ej påbörjad – Preparation II.

## 6. Risk Register

Ej påbörjat – Preparation II.

## 7. Incident Investigation

Ej påbörjad – senare kursfas.

### 7.1 Tillgänglig incidentinformation

Incidentbeskrivningen innehåller följande uppgifter:

- En misstänkt inloggning upptäcktes i Microsoft 365.
- Ett medarbetarkonto har blivit komprometterat.
- Misstänkt aktivitet förekom i kontots brevlåda.
- Kontot kan ha haft åtkomst till patientdokument.
- Omfattningen av eventuell åtkomst eller exponering är ännu okänd.

Det är ännu inte fastställt om patientdokument faktiskt öppnades eller hämtades, vilken information som i så fall berördes eller hur kontot komprometterades.

Uppgifterna ska användas som utgångspunkt för den kommande incidentutredningen. De ska inte tolkas som bevis för att patientdata har läckt ut.

## 8. Incident Response and Containment

Ej påbörjad – senare kursfas.

## 9. Recovery Plan

Ej påbörjad – senare kursfas.

## 10. Supplier Assessment

Ej påbörjad – senare kursfas.

## 11. Post-Incident Review

Ej påbörjad – senare kursfas.

## 12. Regulatory Assessment

Ej genomförd. Det allmänna klientuttalandet om lagar fastställer inte vilka regelverk som faktiskt omfattar MediNova. Detta måste undersökas utifrån relevanta rättskällor.

## 13. Improvement Plan

Ej påbörjad – senare kursfas.

## 14. Management Summary

Skrivs i slutfasen utifrån granskade resultat.

## Nästa steg vecka 1

- [ ] Låt gruppen granska och godkänna utkastet; utse dokumentägare och granskare.
- [ ] Skapa AI-use log och dokumentera vilka AI-förslag som kontrollerats, accepterats eller avvisats.
- [ ] Sammanställ sex faktiska klientfrågor och prioritera tre med motiveringar (gruppens granskning återstår).
- [ ] Skapa roll-/ansvarsmatris och prioritera tre tillgångar med CIA-konsekvenser.
- [ ] Färdigställ och spara ett redigerbart systemkontextdiagram med minst två namngivna dataflöden, trust boundaries och externa beroenden.
- [ ] Lägg till en legend och markera okända komponenter i diagrammet.
- [ ] Uppdatera A/E/U-loggen med nya antaganden och informationsluckor från systemmodellen.
- [ ] Skapa eller färdigställ Working Agreement, sprintmål, task board och Definition of Done.
- [ ] Utse ägare och granskare för gruppens uppgifter.
- [ ] Säkerställ att AI-use log är uppdaterad.

## AI-användning

AI-användningen dokumenteras i mappen Ai. Varje gruppmedlem har en egen mapp där hen fyller i sin egen AI-use log.

## Team

Se vårt [Working Agreement](https://github.com/Togla-b/Medinova-team-kossorna/blob/main/Team/working-agreement.md).
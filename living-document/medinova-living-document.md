
# MediNova – Living Document

**Kurs:** ITSX26 · Kurs 3 – Grundläggande IT-säkerhet och Threat Modelling  
**Grupp:** Team Kossorna  
**Datum:** 2026-12-07  
**Status:** Utkast – Preparation I, vecka 1  
**Ägare/granskare:** Bestäms av gruppen

> Detta är gruppens levande säkerhetsbedömning. Dokumentet uppdateras efterhand. Klientuttalanden, antaganden och informationsluckor ska hållas isär; tekniska detaljer får inte gissas fram.

## 1. Organisation Overview

### 1.1 Verksamhet

MediNova är en fiktiv svensk specialistvårdgivare med cirka 60 medarbetare. Verksamheten omfattar patientkontakt, journalhantering, diagnostik och administration och är beroende av fungerande digitala tjänster.

Kända tjänster och beroenden i kursens klientbriefing är patientportal, elektroniska patientjournaler, uppkopplad diagnostikutrustning, Microsoft 365, betaltjänster och delvis outsourcad IT. Den interna säkerhetskapaciteten är begränsad.

**Vårt uppdrag:** Att hjälpa MediNovas ledning förstå säkerhetsläget *innan* vi rekommenderar säkerhetsåtgärder.

**Källa:** *Welcome to MediNova*, bild 2–3, 2026-12-07.

### 1.2 Verksamhetstjänster och intressenter – preliminärt

| Verksamhetsområde | Kända kopplingar | Möjliga intressenter |
|---|---|---|
| Patientkontakt | Patientportal | Patienter och personal |
| Journalhantering | Elektroniska patientjournaler | Patienter och vårdpersonal |
| Diagnostik | Uppkopplad diagnostikutrustning | Patienter och vårdpersonal |
| Administration | Microsoft 365 och betaltjänster | Administrativ personal, ledning och leverantörer |

Intressenterna och ansvarsfördelningen behöver bekräftas. Tabellen är **inte** en verifierad systemarkitektur.



1.3, ersätt hela avsnittet från “### 1.3” fram till “### 1.4” med detta:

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
- IT-infrastruktur och nätverk motsvaras av zonen *Internal network* i diagrammet, med bl.a. A11 och A12.
- Betaltjänster finns inte i diagrammet och tas upp i A/E/U-loggen.

#### Tidigare prioritering (före tillgångsdiagrammet)

Vi har identifierat fem viktiga tillgångar hos MediNova och rangordnat dem utifrån deras betydelse för verksamheten och patientsäkerheten.

| Prioritet | Kritisk tillgång | Motivering |
|---|---|---|
| 1-Hög | Patientjournaler och medicinska data | Kritiska för patientsäkerheten. Felaktig, läckt eller otillgänglig information kan påverka vården direkt. |
| 2-Hög | Diagnostiksystem och provsvar | Felaktiga eller otillgängliga provsvar kan påverka medicinska beslut och försena vården. |
| 3-Hög | Patientportal och bokningssystem | Viktiga för patientkontakt, tidsbokningar och tillgång till vårdtjänster. |
| 4-Medel | IT-infrastruktur, nätverk och Microsoft 365 | Viktiga för kommunikation, drift och åtkomst till verksamhetens system. |
| 5-Låg | Betaltjänster och Försäkringskassan | Viktiga för betalningar, intyg och administration, men bedöms ha lägre direkt påverkan på vården vid kortare avbrott. |

#### CIA-bedömning

| Tillgång | Konfidentialitet | Riktighet | Tillgänglighet |
|---|---|---|---|
| Patientjournaler och medicinska data | Hög | Hög | Hög |
| Diagnostiksystem och provsvar | Hög | Hög | Hög |
| Patientportal och bokningssystem | Hög | Hög | Hög |
| IT-infrastruktur, nätverk och Microsoft 365 | Hög | Hög | Hög |
| Betaltjänster och Försäkringskassan | Hög | Hög | Låg* |

*Låg tillgänglighetsprioritet avser ett kortare avbrott, inte låga säkerhetskrav. Tjänsterna kan hantera känsliga personuppgifter och betalningsinformation.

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
| IT-infrastruktur, nätverk och Microsoft 365 | Ett användarkonto kapas eller viktiga system blir otillgängliga. | Åtkomstkontroller, övervakning och incidenthantering. |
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

Klientbriefingen nämner patientportal, elektroniska patientjournaler, diagnostikutrustning, Microsoft 365, betaltjänster och delvis outsourcad IT.

### 2.2 Vad vi inte vet

Vi saknar verifierad information om systemens placering och integrationer, var patientdata lagras, autentisering och auktorisering, leverantörernas behörigheter samt tekniska och organisatoriska trust boundaries.

### 2.3 Diagram och dataflöden

MediNovas officiella tillgångs- och systemdiagram (2026-12-10) visar systemets tillgångar (A01–A16) och nätverkszoner, bl.a. *Internet* och *Internal network*. Tillgångarna beskrivs i avsnitt 1.3. Vårt tidigare utkast finns kvar som historik i samma fil.

Se diagrammet här: [Diagram.md](../Diagram-Medinova/Diagram.md)

## 3. Klientmöte 2026-12-07

### 3.1 Klientfrågor och prioriteringar

Följande sex frågor är de frågor som gruppen uppgav att de faktiskt tog med till klientmötet. Tre prioriterades. Frågorna har språkligt förtydligats utan att ändra deras innebörd.

| ID | Klientfråga | Varför behöver vi svaret? | Prioritet |
|---|---|---|---|
| Q01 | Var lagras patientinformationen och vilka har tillgång till den? | För att förstå hur känsliga uppgifter lagras och skyddas. | **Hög – prioriterad** |
| Q02 | Vilka digitala tjänster behövs för att ni ska kunna bedriva vård? | För att förstå vad som är väsentligt för verksamheten och vad som behöver prioriteras. | **Hög – prioriterad** |
| Q03 | Hur är nätverket uppbyggt? | För att kunna identifiera möjliga sårbarheter och förstå hur system hänger ihop. | **Hög – prioriterad** |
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

Svaren ger vissa upplysningar men flera tekniska frågor kvarstår. Ett klientuttalande är evidens för *vad som sades*, inte ett bevis för att tekniska skydd är implementerade eller fungerar.

**Nästa steg:**

Dokumentera eventuella ytterligare svar i efterhand med källa. För in kvarstående informationsluckor i A/E/U-loggen, utse ansvarig och ange hur varje fråga kan verifieras.

## 4. Assumptions, Evidence & Unknowns (A/E/U)

Vi dokumenterar fakta, antaganden och informationsluckor i vår separata A/E/U-logg.

Loggen innehåller källor, verifieringsbehov, prioriteringar och nästa steg.

Se vår [A/E/U-logg](assumptions-evidence-unknowns.md).

Loggen uppdateras när vi får ny information från MediNova.

Viktiga förändringar och slutsatser förs sedan in i Living Document.

## 5. Threat Analysis

Ej påbörjad – Preparation II.

## 6. Risk Register

Ej påbörjat – Preparation II.

## 7. Incident Investigation

Ej påbörjad – senare kursfas.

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

---

## Nästa steg vecka 1

- [x] Låt gruppen granska och godkänna utkastet; utse dokumentägare och granskare.
- [x] Skapa AI-use log och dokumentera vilka AI-förslag som kontrollerats, accepterats eller avvisats.
- [x] Sammanställ sex faktiska klientfrågor och prioritera tre med motiveringar (gruppens granskning återstår).
- [x] Skapa roll-/ansvarsmatris och prioritera tre tillgångar med CIA-konsekvenser.
- [ ] Skapa redigerbart systemdiagram, två namngivna dataflöden och trust boundaries.
- [ ] Skapa working agreement, sprintmål, task board och Definition of Done.


## AI-användning

AI-användningen dokumenteras i mappen [Ai](../Ai/). Varje gruppmedlem har en egen mapp där hen fyller i sin egen AI-use log.

## Team

Se vårt [Working Agreement](../Team/working-agreement.md).

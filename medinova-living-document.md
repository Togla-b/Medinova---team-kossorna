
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

### 1.3 Tillgångar – första arbetslista

| Tillgång (förslag) | Verksamhetsvärde | Möjliga CIA-konsekvenser | Status |
|---|---|---|---|
| Patientjournalinformation | Underlag för patientsäker vård | Röjande, felaktiga uppgifter och otillgänglighet kan påverka vården | Preliminär |
| Patientportaltjänst | Stöd för patientkontakt och journalåtkomst | Obehörig åtkomst eller avbrott kan påverka patienter | Preliminär |
| Diagnostikinformation och tjänst | Stöd för diagnostik | Felaktighet eller avbrott kan påverka vårdarbetet | Preliminär |

**Nästa steg:** Gruppen väljer tre kritiska tillgångar, identifierar ägare och motiverar konfidentialitet, riktighet och tillgänglighet var för sig under workshopen.

## 2. System Overview

### 2.1 Vad vi vet

Klientbriefingen nämner patientportal, elektroniska patientjournaler, diagnostikutrustning, Microsoft 365, betaltjänster och delvis outsourcad IT.

### 2.2 Vad vi inte vet

Vi saknar verifierad information om systemens placering och integrationer, var patientdata lagras, autentisering och auktorisering, leverantörernas behörigheter samt tekniska och organisatoriska trust boundaries.

### 2.3 Diagram och dataflöden

**Inte färdigt.** Under workshop 3 ska gruppen ta fram en redigerbar systemmodell med minst två namngivna dataflöden, externa beroenden och trust boundaries. Diagrammet ska länkas här när det finns.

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

Nedanstående är en **preliminär sammanfattning** som ska samordnas med gruppens separata A/E/U-mall. ID ska kontrolleras mot masterloggen för att undvika dubbletter.

Klientuttalanden styrker vad representanten uppgav, inte teknikens faktiska funktion.

| ID | Typ | Påstående / fråga | Källa / grund | Nästa steg |
|---|---|---|---|---|
| E-001 | Evidence | MediNova bedriver specialistvård och har cirka 60 medarbetare. | Welcome to MediNova, bild 3 | Hänvisa till briefingen |
| E-002 | Evidence | IT är delvis outsourcad och den interna säkerhetskapaciteten är begränsad. | Welcome to MediNova, bild 2–3 | Kartlägg ansvar |
| E-003 | Evidence (klientuttalande) | Representanten uppgav att patienter endast kan se sina egna journaler. | Klientmöte 2026-12-07, CS-002 | Verifiera med behörighetsunderlag |
| E-004 | Evidence (klientuttalande) | Representanten nämnde Microsoft och en aktör från offentlig sektor som leverantörer. | Klientmöte 2026-12-07, CS-003–004 | Identifiera tjänster och leverantörer |
| A-001 | Assumption | Journalsystemet kan vara en av verksamhetens mest kritiska tjänster. | Preliminär bedömning | Fråga verksamhetsansvarig |
| A-002 | Assumption | Den externa IT-leverantören kan ha administrativa behörigheter. | Delvis outsourcad IT | Begär åtkomst-/ansvarsbeskrivning |
| U-001 | Unknown | Var lagras patientinformationen och vilka har åtkomst? | Q01 / CS-002 | Begär informations- och behörighetsunderlag |
| U-002 | Unknown | Vilka digitala tjänster är nödvändiga för att bedriva vård? | Q02 | Fråga verksamhetsansvarig |
| U-003 | Unknown | Hur är nätverket uppbyggt? | Q03 | Begär nätverks-/systemöversikt |
| U-004 | Unknown | Vilka delar av IT-miljön sköter extern IT-leverantör? | Q04 / CS-003–004 | Begär ansvarsmatris och avtal |
| U-005 | Unknown | Hur skyddas information när den transporteras till patientjournalen? Används TLS eller annan lösning? | Q05 | Begär dataflödes- och teknisk dokumentation |
| U-006 | Unknown | Hur upptäcker och hanterar MediNova säkerhetsincidenter idag? | Q06 | Fråga IT-/säkerhetsansvarig |
| U-007 | Unknown | Vilka patientrelaterade lagar och krav avses och hur följs de? | CS-001 | Verifiera mot officiella källor och dokumenterade rutiner |

**Arbetsregel:** I lärarens A/E/U-mall ska varje post också ha ägare, säkerhetsgrad, status, datum, koppling och verifieringsmetod. Historiken ska bevaras även när ett antagande avfärdas eller en fråga besvaras.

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

- [ ] Låt gruppen granska och godkänna utkastet; utse dokumentägare och granskare.
- [ ] Lägg in lärarens A/E/U-mall och skapa minst två poster av varje typ med ansvarig och nästa steg.
- [x] Sammanställ sex faktiska klientfrågor och prioritera tre med motiveringar (gruppens granskning återstår).
- [ ] Skapa roll-/ansvarsmatris och prioritera tre tillgångar med CIA-konsekvenser.
- [ ] Skapa redigerbart systemdiagram, två namngivna dataflöden och trust boundaries.
- [ ] Skapa working agreement, sprintmål, task board och Definition of Done.
- [ ] Skapa AI-use log och dokumentera vilka AI-förslag som kontrollerats, accepterats eller avvisats.

**AI-use note:** ChatGPT har hjälpt till att strukturera detta första utkast utifrån kursunderlag och anteckningar från klientmötet. Gruppen ansvarar för kontroll av uppgifterna och dokumenterar beslut om vad som behålls eller ändras.

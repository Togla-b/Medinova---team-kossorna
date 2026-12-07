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

### 1.5 Client Questions – Boiler Room 2026-12-07

Under klientmötet formulerade gruppen följande frågor för att bättre förstå MediNovas verksamhet, IT-miljö och säkerhetsansvar.

| ID | Klientfråga | Varför behöver vi svaret? | Prioritet |
|---|---|---|---|
| Q01 | Vilka digitala tjänster är mest kritiska för att ni ska kunna bedriva vård? | För att veta vilka tjänster som behöver prioriteras och skyddas. | Hög |
| Q02 | Var lagras patientinformationen och vilka har tillgång till den? | För att förstå hanteringen av känslig information. | Hög |
| Q03 | Vilka delar av IT-miljön ansvarar den externa IT-leverantören för? | För att förstå ansvarsfördelningen. | Hög |
| Q04 | Hur påverkas patientvården om journalsystemet eller diagnostikutrustningen slutar fungera? | För att förstå konsekvenserna vid avbrott. | Normal |
| Q05 | Hur upptäcker och hanterar ni säkerhetsincidenter idag? | För att förstå organisationens befintliga säkerhetskapacitet. | Normal |
| Q06 | Hur säkerhetskopieras patientinformationen och när testades återställningen senast? | För att förstå möjligheten till återställning. | Normal |

**Prioriterade frågor:** Q01, Q02 och Q03.

**Klientens svar:**

- MediNova uppger att de följer patientrelaterade lagar och regler, men specificerade inte vilka.
- Patienter kan enligt klientrepresentanten endast se sina egna journaler.
- Microsoft och en aktör från offentlig sektor nämndes som leverantörer.

**Bedömning:**

Klientrepresentanten arbetar inom sälj och kunde inte besvara alla tekniska frågor. Uppgifterna behöver därför verifieras med tekniskt ansvariga eller relevant dokumentation. Obesvarade frågor och osäkerheter dokumenteras i A/E/U-loggen.

**Nästa steg:** Komplettera med ansvariga för frågorna, dokumentera återstående svar och uppdatera relevanta A/E/U-poster.


Klientrepresentanten arbetade inom sälj och gav övergripande uppgifter som ännu inte är tekniskt verifierade:

| ID | Klientuttalande | Vad behöver verifieras? |
|---|---|---|
| CS-001 | MediNova följer enligt representanten ”standardlagar för patienter”. | Vilka regler avses och hur visas efterlevnaden? |
| CS-002 | Patienter kan enligt representanten bara se sina egna journaler. | Hur fungerar och testas behörighetskontrollerna? |
| CS-003 | Microsoft uppgavs som leverantör. | Vilka tjänster och ansvarsområden avses? |
| CS-004 | En leverantör från ”offentliga sektorn” nämndes. | Vilken aktör och vilka tjänster avses? |

**Källkritik:** Ett klientuttalande är evidens för *vad representanten sa*, inte bevis för att tekniska kontroller finns eller fungerar.

## 4. Assumptions, Evidence & Unknowns (A/E/U)

Nedanstående poster är ett **förslag** att föra över till lärarens separata A/E/U-mall. ID behöver samordnas med gruppen för att undvika dubbletter.

| ID | Typ | Påstående / fråga | Källa / grund | Nästa steg |
|---|---|---|---|---|
| E-001 | Evidence | MediNova bedriver specialistvård och har cirka 60 medarbetare. | Welcome to MediNova, bild 3 | Länka till briefing |
| E-002 | Evidence | IT är delvis outsourcad och den interna säkerhetskapaciteten begränsad. | Welcome to MediNova, bild 2–3 | Kartlägg ansvar |
| A-001 | Assumption | Journalsystemet kan vara en av de mest kritiska tjänsterna. | Preliminär bedömning | Fråga verksamhetsansvarig |
| A-002 | Assumption | Extern IT-leverantör kan ha administrativa behörigheter. | Delvis outsourcad IT | Begär åtkomst-/ansvarsbeskrivning |
| U-001 | Unknown | Vilka digitala tjänster är mest kritiska för vården? | Klientfråga | Fråga verksamhetsansvarig |
| U-002 | Unknown | Var lagras patientinformation och vem kan läsa den? | Klientfråga och CS-002 | Begär system- och behörighetsunderlag |
| U-003 | Unknown | Vilket ansvar och vilken åtkomst har externa IT-leverantörer? | Klientfråga och CS-003–004 | Begär avtal/ansvarsmatris |
| U-004 | Unknown | Hur upptäcks och hanteras säkerhetsincidenter? | Klientfråga | Fråga IT-/säkerhetsansvarig |

**Arbetsregel:** I A/E/U-mallen ska även ägare, säkerhetsgrad, status, datum, kopplingar och verifieringssteg fyllas i. Historiken ska bevaras.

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
- [ ] Sammanställ minst sex klientfrågor och prioritera tre med motiveringar.
- [ ] Skapa roll-/ansvarsmatris och prioritera tre tillgångar med CIA-konsekvenser.
- [ ] Skapa redigerbart systemdiagram, två namngivna dataflöden och trust boundaries.
- [ ] Skapa working agreement, sprintmål, task board och Definition of Done.
- [ ] Skapa AI-use log och dokumentera vilka AI-förslag som kontrollerats, accepterats eller avvisats.

**AI-use note:** ChatGPT har hjälpt till att strukturera detta första utkast utifrån kursunderlag och anteckningar från klientmötet. Gruppen ansvarar för kontroll av uppgifterna och dokumenterar beslut om vad som behålls eller ändras.

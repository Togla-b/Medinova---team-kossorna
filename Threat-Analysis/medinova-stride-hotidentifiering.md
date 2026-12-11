
# MediNova – Hotidentifiering med STRIDE

**Kurs:** ITSX26 · Kurs 3  
**Grupp:** Team Kossorna  
**Ansvarig:** Gabriel – SOC Analyst / Product Owner  
**Status:** Preliminär hotidentifiering · 2026-12-10  
**Task Board:** Identifiera hot med STRIDE från Sophias diagram.

## 1. Syfte och underlag

Syftet är att identifiera **möjliga hot** mot MediNovas tillgångar, dataflöden och förtroendegränser (trust boundaries) med STRIDE. Vi utgår från:

1. Sophias **Network diagram.webp – Asset Diagram (for STRIDE Analysis)**, med tillgångarna **A01–A16**, flödena **F1–F10** och illustrerade nät-/förtroendegränser.
2. **Workshop 2 – Medinova card.pdf**, med scenariot om misstänkt Microsoft 365-inloggning, ett komprometterat medarbetarkonto, misstänkt aktivitet i e-postlådan och möjlig åtkomst till patientdokument. Omfattningen är okänd.
3. Martins **MediNova_dataflodesdiagram.pdf**, ett preliminärt grupputkast som kompletterande stöd för verksamhetsflöden och informationsluckor.
4. Gruppens **Living Document** och **A/E/U-logg**.

**Avgränsning:** Detta är en första hotidentifiering, **inte** en färdig riskvärdering eller bekräftelse på att sårbarheterna finns. Sophias diagram är ett underlag för hotmodellering och bevisar inte att MediNova faktiskt har exempelvis WAF, SIEM, KMS eller exakt de nätzoner som visas. Teknisk arkitektur och kontroller behöver verifieras.

> **Viktigt om ID:** A01–A16 nedan är **tillgångs-ID i Sophias diagram**. De är inte samma sak som A-001, A-002 osv. i gruppens **Assumptions-logg**. På samma sätt avser F1–F10 här **Sophias dataflöden**, inte Martins F1–F12.

## 2. STRIDE – vad letar vi efter?

| STRIDE | Hottyp | Fråga vi ställer |
|---|---|---|
| **S – Spoofing** | Identitetsförfalskning | Kan någon utge sig för att vara en patient, medarbetare eller leverantör? |
| **T – Tampering** | Manipulation | Kan information, loggar eller system ändras utan tillstånd? |
| **R – Repudiation** | Bristande spårbarhet | Kan en aktör förneka en handling eftersom tillförlitliga loggar saknas? |
| **I – Information Disclosure** | Informationsläckage | Kan patientuppgifter eller annan skyddsvärd information röjas? |
| **D – Denial of Service** | Tillgänglighetsangrepp | Kan viktiga vårdtjänster bli otillgängliga? |
| **E – Elevation of Privilege** | Behörighetseskalering | Kan någon få större åtkomst än sin roll medger? |

## 3. Identifierade hot – första utkast

| Hot-ID | STRIDE | Tillgång / flöde i Sophias diagram | Möjligt hotscenario | Möjlig konsekvens | Vad behöver verifieras? |
|---|---|---|---|---|---|
| **T-01** | **S** | **A06** Identity provider, **A07** Email & collaboration, **F3/F10** | En angripare använder ett komprometterat medarbetarkonto för att uppträda som en legitim användare i Microsoft 365 eller andra anslutna tjänster. | Obehörig åtkomst till e-post och eventuellt känsliga dokument. | Inloggningsloggar, autentiseringsmetod/MFA, kontobehörigheter, aktiva sessioner och vilka tjänster kontot når. |
| **T-02** | **T** | **A08** Patientjournal, **A09** Patient data repository, **F5** | En angripare eller obehörig användare ändrar en journaluppgift eller patientdata. | Felaktiga uppgifter kan påverka vårdbeslut och patientsäkerhet. | Vem får skriva/ändra data? Finns ändringshistorik, integritetskontroller och återställningsmöjlighet? |
| **T-03** | **R** | **A15** Logging & monitoring, **A08/A09**, **F7** | Det går inte att säkert koppla läsning eller ändring av patientuppgifter till en viss användare eftersom loggningen är ofullständig eller kan manipuleras. | Svårt att utreda incidenter och visa vem som gjort vad. | Vilka händelser loggas? Sparas användaridentitet, tidpunkt och åtgärd? Skyddas loggarna? |
| **T-04** | **I** | **A09** Patient data repository, **A04** Patient portal, **F2/F5** | En patient eller extern användare får obehörig åtkomst till en annan patients uppgifter, exempelvis på grund av felaktig behörighetskontroll. | Röjande av känsliga patientuppgifter och förlorat förtroende. | Hur kontrolleras att rätt patient får rätt data? Finns åtkomstloggar och godkända tester av behörighet? |
| **T-05** | **D** | **A04** Patient portal, **F1**, DMZ | Patientportalen överbelastas eller blir otillgänglig genom ett tillgänglighetsangrepp. | Patienter kan inte använda portalen; bokning och kontakt med vården kan störas. | Finns skydd mot överbelastning, driftövervakning och alternativa rutiner? |
| **T-06** | **E** | **A02** Supplier staff, **A11** Admin systems, **F4**, management boundary | Ett leverantörskonto eller ett begränsat konto får åtkomst till administrativa funktioner med högre behörighet än avsett. | Angriparen kan påverka flera interna system eller komma åt skyddsvärd information. | Har leverantören administratörsåtkomst? Hur avgränsas och granskas privilegierade konton? |
| **T-07** | **T** | **A13** Backup storage, **F8** | En angripare manipulerar eller raderar säkerhetskopior för att försvåra återställning. | Längre driftstopp och risk att viktig information inte kan återställas. | Finns skyddade säkerhetskopior, åtkomstbegränsning och testad återläsning? |
| **T-08** | **I** | **A07** Email & collaboration, **A06** Identity provider, **F3** | Ett komprometterat konto används för att läsa e-post eller dokument som kan innehålla patientinformation. | Känsliga uppgifter kan bli röjda; incidentens omfattning kan vara svår att fastställa. | Vilka meddelanden/dokument öppnades eller delades? Finns auditloggar och data om åtkomst? |

### Koppling till incidentkortet

I **MediNova-kortet** anges att ett misstänkt Microsoft 365-inloggningsförsök upptäcks och att senare evidens visar ett **komprometterat medarbetarkonto** och **misstänkt aktivitet i e-postlådan**. Möjlig åtkomst till patientdokument nämns, men **omfattningen är okänd**.

Det ger särskild relevans åt **T-01** och **T-08**, men innebär **inte** att andra hot i tabellen har inträffat. Det visar inte heller i sig att patientdokument faktiskt har läckt ut.

## 4. Trust boundaries att undersöka

| Gräns i lärarens modell | Exempel på vad som kan gå fel | Kopplade hot |
|---|---|---|
| **Extern användare / Internet → DMZ och patientportal** | Falsk identitet, obehörig åtkomst eller överbelastning. | T-04, T-05 |
| **DMZ → interna tjänster och patientdata** | En till synes giltig förfrågan passerar utan tillräcklig behörighetskontroll. | T-04 |
| **Leverantör / administrationsmiljö → interna system** | Privilegierade konton används på fel sätt eller får för bred åtkomst. | T-06 |
| **Interna system → loggning och backup** | Spårbarhet eller återställningsmöjlighet kan påverkas. | T-03, T-07 |

**Obs:** De faktiska gränsernas tekniska placering och de specifika skydden är ännu inte verifierade hos MediNova.

## 5. Informationsluckor att följa upp

Vi återanvänder öppna poster i gruppens A/E/U-logg i stället för att skapa dubbletter:

- **U-001:** Var lagras patientinformation och vilka har åtkomst? Relevant för T-02, T-04 och T-08.
- **U-003:** Hur är nätverket uppbyggt? Relevant för trust boundaries och T-05/T-06.
- **U-004:** Vad ansvarar IT-leverantören för? Relevant för T-06.
- **U-005:** Hur skyddas information vid överföring? Relevant för T-02 och T-04.
- **U-006:** Hur upptäcks och hanteras säkerhetsincidenter? Relevant för T-01, T-03 och T-08.

**Förslag till nya frågor att pröva mot befintlig logg före tillägg:** Hur verifieras behörighet när patienten begär journaldata? Vilka Microsoft 365-auditloggar finns tillgängliga för incidentutredning? Har återläsning från backup testats? Gruppen bör först kontrollera att frågorna inte redan täcks av befintliga U-poster.

## 6. Sammanfattning

Vi har identifierat åtta möjliga hotscenarier inom STRIDE:s sex kategorier och kopplat dem till tillgångar, dataflöden och trust boundaries i lärarens diagram. Incidentkortet gör komprometterade användarkonton och obehörig åtkomst till patientdokument särskilt relevanta att undersöka. Hoten är preliminära och inte riskvärderade eller tekniskt verifierade.

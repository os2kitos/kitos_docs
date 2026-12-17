---
title: Cerivo integrationsguide
layout: default
nav_order: 3
parent: Kitos Api
---

# KITOS Guide

| Owner | Karen Syppli Hansen |
|---|---|
| Tags | |

Guide til integration mellem Kitos og Cerivo. De felter som i dag er låst i Cerivo og trækkes over fra Kitos er følgende:

## Systemer

| Kitos | Cerivo |
|---|---|
| IT system | System navn |
| Beskrivelse<br>Systemforside → Data fra IT Systemkataloget → Beskrivelse | Beskrivelse |
| “Systemadministrator” eller “Systemansvarlig” | Ansvarlig ⚠ |
| “Systemejer” | Ejer ⚠ |
| Lokale referencer | Vedhæftninger |

## Leverandører

| Kitos | Cerivo |
|---|---|
| Leverandør<br>Systemer → Kontrakter → Leverandør | Leverandør<br>Importeres med forbindelse til det system det er forbundet til gennem kontrakt |
| Databehandler<br>Databehandling → Forside → Databehandler | Leverandør<br>Importeres uden forbindelse til et system |
| Kontraktejer<br>Kontrakter → Kontraktroller → Kontraktejer | Ansvarlig person ⚠ |

> ⚠️ Personer kan kun synkroniseres fra Kitos til Cerivo såfremt de er oprettet som brugere i Cerivo.

> ℹ️ Såfremt man har angivet flere personer som systemansvarlig eller systemejer i Kitos, vil de ikke alle komme over i Cerivo. Der kan kun stå en person som ejer/ansvarlig i Cerivo. Det vil være personen der først har fået tildelt rollen (og derved står listet øverst på oversigten i Kitos) der sættes som ejer/ansvarlig i Cerivo.

> 🗒️ Kun de brugere med begrænset adgang, som har rollen som systemejer, vil kunne se systemer i Cerivo.
>
> Skal systemansvarlige se “deres” tildelte systemer, skal de have enten standard-, superbruger- eller administrator-adgang.

## Hvordan sættes integrationen til Kitos op?

For at sætte integrationen op mellem KITOS og Cerivo skal man bruge en API-bruger hos Kitos. Det står jer frit for, om I ønsker at stå for opsætningen selv (dertil kan vi sende jer en guide) eller giver os tilladelse til at kontakte Kitos Support på jeres vegne, da vi allerede har en aktiv API-bruger.

Såfremt I ønsker at vi står for opsætningen kræver at, at I opretter vores Product Owner Karen som bruger med administrator-adgang i jeres system. Efter integrationen er sat op kan I til enhver tid slette hende igen, uden det påvirker noget.

- Karen WR: [karen@wiredrelations.com](mailto:karen@wiredrelations.com)

Hvis I indvilger, står vi derefter for at kontakte KITOS og sætte integrationen op. Det kan tage om til to uger afhængig af hvor lang svartid KITOS har.

Hvilken fremgangsmåde vil passe jer bedst?

## Hvor kan jeg finde og tilknytte systemroller i Kitos?


<img width="1884" height="776" alt="image" src="https://github.com/user-attachments/assets/96de4c88-c61a-42ab-9837-8ac1b07bb66c" />

<br>

## Hvordan fungerer synkroniseringen?

Når integrationen er opsat vil det være muligt at gå ind under Tandhjulet i øverste højre hjørne → Integrationer → Kitos og trykke på knappen "Import" for at synkronisere indholdet i Cerivo med Kitos.

Dette betyder, at synkroniseringen ikke sker automatisk, men I kan køre den så ofte som I ønsker, og I behøver derfor ikke at have alt klar inden første import køres. Der er ingen grund til at vente med at komme i gang 🙂


<img width="1334" height="615" alt="image" src="https://github.com/user-attachments/assets/50202b7c-b17a-4c76-bf84-6f0b70714a44" />

<br>


Det kan være en idé at oprette en tilbagevendende opgave, der hjælper med at minde jer om at køre importen, som kan gentages en gang i måneden/kvartalen/halvårligt afhængig af hvor hyppigt I opdaterer Kitos.

## Når systemer/leverandører slettes i Kitos

Når man kører import i Cerivo vil nye systemer og leverandører, der er oprettet i Kitos altid blive trukket med over og oprettet, MEN hvis et system eller leverandør bliver slettet i Kitos vil systemet/leverandøren ikke blive slettet i Cerivo. I stedet vil deres “logo” på system siden blive farvet gult.


<img width="1286" height="715" alt="image" src="https://github.com/user-attachments/assets/c80d29c5-1b7f-4712-915b-b37781f70edc" />

<br>

Dette er ud fra en logik om at bevare data og minimere risikoen for at de oplysninger man har beriget et system/leverandør med i Cerivo vil gå tabt hvis et system/leverandør slettes ved en fejl i Kitos. Det er derfor nødvendigt at slette gamle/udgåede systemer/leverandører i Cerivo når de ikke længere er relevante at have registrerede.

Såfremt man har regelmæssig udskiftning i hvilke systemer/leverandører man har, kan det være en idé at sætte en tilbagevendende opgave op, som minder en om at forholde sig til slettede systemer fra Kitos i Cerivo.

## Forbindelse mellem system og leverandør

Integrationen fra Cerivo til Kitos er sat sådan op, at en leverandør bliver koblet på et system i Cerivo, såfremt de to er forbundet gennem en kontrakt i Kitos.

## Hvor vil du administrere dine data?

Med integrationen kan man vælge hvorvidt Cerivo eller Kitos skal være styrende for data’en omfattet af integrationen.

Vælger man at Kitos er styrende, betyder det at integrationen låser felter som “Ansvarlig” “Ejer” og “Leverandør” på systemerne.

Hvis man vælger at Cerivo er styrende, vil integrationen stadig hente alle oplysninger. Men man kan redigere i dem i Cerivo, og ændringer foretaget vil ikke overskrives af fremtidige synkroniseringer.


<img width="963" height="701" alt="image" src="https://github.com/user-attachments/assets/7e226442-9da7-49c1-a31b-4eed5e907f13" />

<br>


### Opmærksomhedspunkt

Det er vigtigt at vide, at den beslutning man tager gerne skal være en der er relativt permanent, på trods af at det er let rent indstillingsmæssigt at ændre. Hvis man har valgt at berige leverandør-feltet i Wired Realtions og senere vælger at skifte over til Kitos, så vil feltet blive overskrevet af Kitos, og den information man har udfyldt i Cerivo vil gå tabt. Derfor er det vores kraftige anbefaling, at det ikke er noget man slår til og fra fra tid til anden.

Hvis man er i tvivl om hvordan dette fungerer eller hvilke overvejelser man skal gøre sig inden man vælger, er man altid velkommen til at spørge, og så hjælper vi med afklaring.

# Oplysninger der ikke kommer med fra Kitos
(og hvorfor)

Kitos rummer mange informationer, der potentielt er relevante for måden man arbejder med sit GDPR-arbejde. Det er dog ikke alt der kan eller bør trækkes med over i Cerivo. Nedenfor lister vi de informationer, som der er taget stilling til ikke vil komme med over i Cerivo og hvorfor.

## Personoplysninger

Vi importerer hverken kategorier af registrerede eller personoplysninger fra Kitos til Cerivo, da granuleringen ikke er den samme. I Kitos listes kategorier af registrerede og personoplysninger separat, mens de i Cerivo forbindes, så det tydeligt fremgår hvis der behandles flere personoplysninger om en bestemt kategori.

**Et eksempel kunne være:**

- **Kitos**
  - Børn, Forældre, Fagpersonale
  - Almindelige persondata (f.eks. navn, adresse, telefonnummer, e-mail, CPR-nr, titel mm.), Oplysninger om race og etnisk oprindelse, Helbredsoplysninger, Religiøs og filosofisk opfattelse, Politisk holdning, Fagforeningsmæssigt tilhørsforhold, Straffedomme og lovovertrædelser

- **Cerivo**
  - Børn: Adresse, CPR-nummer, Navn, Helbredsoplysninger, Politisk, religiøs eller filosofisk overbevisning, Race eller etnisk oprindelse
  - Forældre: Adresse, CPR-nummer, Email, Navn, Telefonnummer, Politisk, religiøs eller filosofisk overbevisning, Race eller etnisk oprindelse
  - Fagpersonale: Adresse, CPR-nummer, Email, Navn, Stilling, Telefonnummer, Politisk, religiøs eller filosofisk overbevisning, Race eller etnisk oprindelse, Strafbare forhold

**Kitos** | **Cerivo**

<img width="867" height="611" alt="image" src="https://github.com/user-attachments/assets/c84a6c62-fa45-462f-8d99-9c2ca88ae8d8" />

<br>

## Underdatabehandlere

Vi importerer ikke underdatabehandlere fra Kitos, da indholdet relateret til underdatabehandlere i de to platforme ikke har samme fokus. Informationen i Kitos omfatter underdatabehandlerens navn og CVR-nummer, mens informationen i Cerivo har særligt fokus på underdatabehandlernes lokation. Dette muliggør et bedre overblik over databehandlere med underdatabehandlere i usikre tredjelande, så man kan være opmærksom på dette når man fører tilsyn.

Nedenfor kan ses eksempel på hvordan registreringen af underdatabehandlere ser ud i de to systemer.

**Kitos**


<img width="1578" height="658" alt="image" src="https://github.com/user-attachments/assets/d9e40e5f-2198-4882-b9f5-ee6032aa9b09" />

<br>

**Cerivo**


<img width="980" height="428" alt="image" src="https://github.com/user-attachments/assets/90b23067-d577-4b90-be3c-8169fef36d8b" />

<br>

Da landeangivelsen i Kitos ikke står som en særskilt information (står som parentes frem for en kolonne for sig) kan denne information ikke trækkes med over i Cerivo, og det vil derfor ikke tilføje værdi i arbejdet i Cerivo at trække underdatabehandlerne over, da man alligevel ville skulle gå alle igennem for at tilføje land og retsligt grundlag for overførsel af af personoplysninger (såfremt uden for EU/usikkert tredjeland).

## Overførsel til usikkert tredjeland

I Kitos kan man angive om der overføres personoplysninger til usikkert tredjeland (ja/nej-spørgsmål) under Databehandling → Forside → Overførsel til usikkert 3. land. Svaret på dette spørgsmål trækkes ikke med over i Cerivo, da dette ikke følger logikken i systemet, hvor man angiver en databehandlers specifikke geografiske placering (land), og så ved systemet om dette er et usikkert tredjeland eller ej og beder om retsligt grundlag for overførsel af personoplysninger såfremt det er nødvendigt (ved usikre tredjelande).

Nedenfor kan man se markeringerne i de to systemer:

**Kitos**


<img width="1614" height="511" alt="image" src="https://github.com/user-attachments/assets/dc39b46b-1266-4c59-94fe-57d2e6d3c1ac" />

<br>

**Cerivo**


<img width="1040" height="475" alt="image" src="https://github.com/user-attachments/assets/413cad07-94d4-4977-bb6b-9b0531582a2a" />

<br>


## ✅ Undgå dobbeltarbejde

I relation til alle ovenstående emner, som man kan arbejde med både i Kitos og Cerivo, og som ikke kommer med i importen er det vigtigt at huske, at det ikke er et krav at informationen skal udfyldes i begge systemer.

Det vigtigste er, at I arbejder med de informationer der er vigtige for jer, de steder der giver bedst mening for jer.

Vores opfordring er, at I tager stilling som organisation til, om I ønsker/skal/har brug for at arbejde med oplysningerne i Kitos eller Wired Realtions, og så holder jer til at arbejde med informationerne i det system I vælger.


---
title: Systemforsiden
layout: default
nav_order: 2
parent: System modulet
---

 
# Fanen "Systemforside"
Her er en række lokale felter, hvor man kan indtaste informationer, der er specifikke for din kommunes anvendelse af systemet.
Disse felter er inddelt i rubrikker, som beskrives herunder.

<img width="1310" height="1211" alt="image" src="https://github.com/user-attachments/assets/c572e5bf-6e52-4bb1-b00c-577d5080d394" />


## Systeminformation



### Feltet "Systemnavn" (lokalt)

Angiv det lokale navn eller kaldenavn, som systemet er kendt under i organisationen. Dette kan anvendes, hvis systemet benævnes anderledes end det officielle systemnavn.

### Feltet "Systemnavn ID" (lokalt)

Angiv et lokalt ID, registreringsnummer eller anden intern reference, som anvendes til at identificere systemet i organisationen.

### Feltet "Version"

Angiv den version af systemet, som kommunen benytter. Oplysningen kan være relevant i forbindelse med support, ændringshåndtering og dokumentation.

### Feltet "Tekniske systemtyper"

Angiv hvilken teknisk kategori systemet tilhører.

### "Feltet "IT-systemet driftes"

Angiv hvor systemet driftes, f.eks. hos leverandøren (eksternt), i kommunens eget datacenter (on-premise) eller i en hybrid løsning.

### Feltet "Antal brugere"

Angiv det omtrentlige antal brugere af systemet i kommunen. Oplysningen registreres i intervaller.

### Feltet "Klassifikation af data i systemet"

Angiv systemets dataklassifikation i henhold til kommunens informationssikkerhedspolitik og gældende retningslinjer for informationssikkerhed.

Hvilken type af data håndteres i systemet.

Registrering af disse oplysninger kan bruges til at definere et sikkerhedsniveau for informationssikkerheden på systemet.

### Feltet "Indeholder AI-teknologi"

Angiv om systemet anvender AI-teknologi (kunstig intelligens) som en del af funktionaliteten.

### Feltet "Licens- og kodegrundlag"

Angiv systemets licens- eller kodegrundlag, f.eks. Open Source, proprietær software eller en specifik teknologiplatform.

### Feltet "Systemets overordnede formål"

Beskriv kort systemets formål og anvendelse i organisationen.

Feltet er begrænset til 1.000 tegn, da KITOS ikke er et dokumentbærende system.

### Feltet "Note"

Anvend feltet til supplerende oplysninger eller bemærkninger, som ikke naturligt registreres i de øvrige felter.

<br>

## Systemkritikalitet

Systemkritikalitet beskriver, hvor kritisk et system er for organisationens opgaveløsning, drift og efterlevelse af lovgivningsmæssige krav.

### Feltet "Forretningskritisk system"

Angiv om systemet er forretningskritisk for organisationen.

Et forretningskritisk system understøtter centrale arbejdsprocesser, hvor nedbrud eller utilgængelighed vil have væsentlig betydning for organisationens drift.

### Feltet "Samfundskritisk system"

Angiv om systemet er samfundskritisk i henhold til NIS2-lovgivningen.

Oplysningen kan anvendes til at identificere systemer, der understøtter kritiske eller vigtige tjenester.

### Feltet "Kritikalitet"

Angiv systemets kritikalitet ud fra organisationens egen vurdering.

Der kan anvendes forskellige scoringsmodeller, som administreres af Lokal Admin.

**Bemærk:** K1-K4-skalaen følger SKI's scoringsmodel for kritikalitet og anbefalinger fra KL.

### Feltet "Reference for kritikalitetsvurdering"

Angiv en reference eller et link til den dokumentation, analyse eller vurdering, som ligger til grund for systemets kritikalitetsniveau.

### Feltet "Systemkritikalitet sidst opdateret"

Viser datoen for den seneste ændring af oplysningerne i rubrikken **"Systemkritikalitet"**.

Oplysningen kan anvendes til opfølgning og periodisk revision af vurderingen.


## Systemanvendelse

### Feltet "Taget i anvendelse af"

Viser hvilken bruger i din organisation der har taget systemet i anvendelse fra systemkataloget.

### Feltet "Ibrugtagningsdato"

Angiv datoen for, hvornår systemet blev taget i anvendelse af organisationen.

### Feltet "Slutdato for anvendelse"

Angiv datoen for, hvornår systemet ikke længere anvendes.

Når et system udfases, kan slutdatoen bruges til dokumentation og opfølgning på afviklingsaktiviteter.

### Feltet "Livscyklus"

Angiv hvor i systemets livscyklus systemet befinder sig.

Dette felt har relation til og påvirker systemets status.

- Ikke i drift - **IKKE AKTIVT**
- Under afprøvning - **IKKE AKTIVT**
- Under indfasning - **AKTIVT**
- I drift - **AKTIVT**
- Under udfasning - **AKTIVT**

### Feltet "Status"

Viser om systemet er **AKTIVT** eller **IKKE AKTIVT**.

Hvis systemet er markeret som **IKKE AKTIVT**, kan du holde markøren over statusindikatoren for at se årsagen til, at systemet ikke længere betragtes som aktivt.

### Feltet "Sidst redigeret (bruger)"

Viser navnet på den bruger, som senest har foretaget ændringer i systemregistreringen.

### Feltet "Sidst redigeret (dato)"

Viser dato for den seneste ændring på systemregistreringen.


## Webtilgængelighed

Angiv om systemet lever op til kravene om webtilgængelighed.

WCAG er en forkortelse for *Web Content Accessibility Guidelines* og er den internationale standard for webtilgængelighed.

Webtilgængelighed handler om, at alle borgere, herunder personer med handicap eller funktionsnedsættelser, skal kunne anvende digitale løsninger på lige fod med andre borgere.

### Hvornår leverandøren har udført gennemsynet

Angiv datoen for leverandørens seneste gennemgang af systemets webtilgængelighed.

Oplysningen kan anvendes til at dokumentere, hvornår systemet senest er blevet vurderet i forhold til gældende krav og standarder.

### Noter

Anvend feltet til supplerende oplysninger om webtilgængelighed, herunder eventuelle kendte udfordringer, planlagte forbedringer, dispensationsforhold eller referencer til yderligere dokumentation.

## Fjern anvendelse - Anvendelseshistorik

Når du klikker **"Fjern anvendelse"** kan man enten vælge at bekræfte og nedlægge systemet og slette alt tilhørende data eller vælge at gemme udvalgt **"anvendelseshistorik"** på systemet.

Følgende anvendelseshistorik kan gemmes på systemet, hvis det aktivt vælges:

- Ibrugtagningsdata: Udfyldes automatisk af systemet
- Udfasningsdato: Den dag systemet udfases af kommunen
- Navngivning på ESDH-Sag – Sagens navn
- Kommentar – Frit tekst felt
- Arkiveringsnavn – Fastlåst navn på systemet den dag det blev taget ud af anvendelse
- Lokalt systemnavn – Hvis kommunen har angivet et lokalt systemnavn
- Lokalt systemnavn ID – Hvis kommunen har angivet et lokalt systemnavn
- Nuværende systemnavn – Dette navn holdes opdateret via systemkataloget
- Udfaset af: Hvem har taget system ud af anvendelse og bevaret historikken
- Referencer/link – Der kan tilføjes flere links

*Se også vejledingen omkring anvendelseshistorik - Find den i menuen til venste*

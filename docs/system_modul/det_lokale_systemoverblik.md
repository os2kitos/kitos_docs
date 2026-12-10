---
title: Det lokale systemoverblik
layout: default
nav_order: 3
parent: System modulet
---

# Det lokale systemoverblik

Når et system er taget i anvendelse fra systemkataloget, tilføjes det automatisk til den lokale liste over dine IT-systemer - Det lokale systemoverblik.

<img width="2558" height="567" alt="image" src="https://github.com/user-attachments/assets/edd405fe-eccd-4b13-bbec-30b3ae824436" />


Der nedarves fællesoffentligt stamdata fra systemkataloget og der åbnes op for lokale registreringer på systemet.
Der kan skiftes imellem lokal data og data fra systemkataloget, ved at benytte de øverste faner på siden:

<img width="2011" height="1181" alt="image" src="https://github.com/user-attachments/assets/dd0b94c8-236b-4e0b-98fa-a5aa3a9f9ccd" />


I venstremenuen kan du navigere mellem de forskellige faner hvor der kan tilføjes lokal data:

- Systemforside
- Kontrakter
- Databehandling
- GDPR
- Systemroller
- Organisation
- Relationer
- Udstillede snitflader
- Arkivering
- Hierarki
- Lokale KLE
- Advis
- Lokale referencer

<img width="376" height="955" alt="image" src="https://github.com/user-attachments/assets/ca76d0f5-d0f8-4f39-ad79-006d23da2975" />


Bemærk her, at det er muligt for kommunens lokaladministrator at skjule felter og faner, hvis man ikke har behov for alle indtastningsfelter i Kitos.

---

# Systemforsiden
Her er en række lokale felter, hvor man kan indtaste informationer, der er specifikke for din kommunes anvendelse af systemet.
Disse felter er inddelt i rubrikker, som beskrives herunder.

<img width="1310" height="1211" alt="image" src="https://github.com/user-attachments/assets/c572e5bf-6e52-4bb1-b00c-577d5080d394" />


## System information



### Systemnavn (lokalt)

Angiv det lokale navn eller kaldenavn, som systemet er kendt under i organisationen. Dette kan anvendes, hvis systemet benævnes anderledes end det officielle systemnavn.

### Systemnavn ID (lokalt)

Angiv et lokalt ID, registreringsnummer eller anden intern reference, som anvendes til at identificere systemet i organisationen.

### Version

Angiv den version af systemet, som kommunen benytter. Oplysningen kan være relevant i forbindelse med support, ændringshåndtering og dokumentation.

### Tekniske systemtyper

Angiv hvilken teknisk kategori systemet tilhører.

### IT-systemet driftes

Angiv hvor systemet driftes, f.eks. hos leverandøren (eksternt), i kommunens eget datacenter (on-premise) eller i en hybrid løsning.

### Antal brugere

Angiv det omtrentlige antal brugere af systemet i kommunen. Oplysningen registreres i intervaller.

### Klassifikation af data i systemet

Angiv systemets dataklassifikation i henhold til kommunens informationssikkerhedspolitik og gældende retningslinjer for informationssikkerhed.

Hvilken type af data håndteres i systemet.

Registrering af disse oplysninger kan bruges til at definere et sikkerhedsniveau for informationssikkerheden på systemet.

### Indeholder AI-teknologi

Angiv om systemet anvender AI-teknologi (kunstig intelligens) som en del af funktionaliteten.

### Licens- og kodegrundlag

Angiv systemets licens- eller kodegrundlag, f.eks. Open Source, proprietær software eller en specifik teknologiplatform.

### Systemets overordnede formål

Beskriv kort systemets formål og anvendelse i organisationen.

Feltet er begrænset til 1.000 tegn, da KITOS ikke er et dokumentbærende system.

### Note

Anvend feltet til supplerende oplysninger eller bemærkninger, som ikke naturligt registreres i de øvrige felter.

<br>

## Systemkritikalitet

Systemkritikalitet beskriver, hvor kritisk et system er for organisationens opgaveløsning, drift og efterlevelse af lovgivningsmæssige krav.

### Forretningskritisk system

Angiv om systemet er forretningskritisk for organisationen.

Et forretningskritisk system understøtter centrale arbejdsprocesser, hvor nedbrud eller utilgængelighed vil have væsentlig betydning for organisationens drift.

### Samfundskritisk system

Angiv om systemet er samfundskritisk i henhold til NIS2-lovgivningen.

Oplysningen kan anvendes til at identificere systemer, der understøtter kritiske eller vigtige tjenester.

### Kritikalitet

Angiv systemets kritikalitet ud fra organisationens egen vurdering.

Der kan anvendes forskellige scoringsmodeller, som administreres af Lokal Admin.

**Bemærk:** K1-K4-skalaen følger SKI's scoringsmodel for kritikalitet og anbefalinger fra KL.

### Reference for kritikalitetsvurdering

Angiv en reference eller et link til den dokumentation, analyse eller vurdering, som ligger til grund for systemets kritikalitetsniveau.

### Systemkritikalitet sidst opdateret

Viser datoen for den seneste ændring af oplysningerne i rubrikken **"Systemkritikalitet"**.

Oplysningen kan anvendes til opfølgning og periodisk revision af vurderingen.


## Systemanvendelse

### Taget i anvendelse af

Viser hvilken bruger i din organisation der har taget systemet i anvendelse fra systemkataloget.

### Ibrugtagningsdato

Angiv datoen for, hvornår systemet blev taget i anvendelse af organisationen.

### Slutdato for anvendelse

Angiv datoen for, hvornår systemet ikke længere anvendes.

Når et system udfases, kan slutdatoen bruges til dokumentation og opfølgning på afviklingsaktiviteter.

### Livscyklus

Angiv hvor i systemets livscyklus systemet befinder sig.

Dette felt har relation til og påvirker systemets status.

- Ikke i drift - **IKKE AKTIVT**
- Under afprøvning - **IKKE AKTIVT**
- Under indfasning - **AKTIVT**
- I drift - **AKTIVT**
- Under udfasning - **AKTIVT**

### Status

Viser om systemet er **AKTIVT** eller **IKKE AKTIVT**.

Hvis systemet er markeret som **IKKE AKTIVT**, kan du holde markøren over statusindikatoren for at se årsagen til, at systemet ikke længere betragtes som aktivt.

### Sidst redigeret (bruger)

Viser navnet på den bruger, som senest har foretaget ændringer i systemregistreringen.

### Sidst redigeret (dato)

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

---

# Kontrakter

I fanen **Kontrakter** kan du se en oversigt over de kontrakter i kontraktmodulet, som er tilknyttet det aktuelle IT-System.

Du kan vælge hvilken af disse kontrakter, der er den kontrakt, der eventuelt skal afgøre om systemet er aktivt.

**[Indsæt billede her]**

Er der ikke valgt en kontrakt eller er den valgte kontrakt gyldig, vil systemet få status aktiv ifølge markeret kontrakt.

Bemærk her, at det kun er hvis du har markeret, at kontrakten skal afgøre om systemet er aktivt, at leverandøren af kontrakten vises i systemoversigten.

Hvis du vil vide mere om, hvordan kontrakter registreres, kan du finde yderligere information i vejledningen til Kontraktmodulet.

---

# Databehandling

I fanen **Databehandling** kan du se en oversigt over de databehandlingsregistreringer, der er lavet i Databehandlingsmodulet, som er tilknyttet det aktuelle IT-System.

Tilknytningen sker altså i Databehandlingsmodulet.

**[Indsæt billede her]**

---

# GDPR

I fanen **GDPR** kan du angive oplysninger vedrørende GDPR for systemet.

Alt efter hvad du markerer, vil der være forskellige felter, der åbner sig.

**[Indsæt billede her]**

Der er flere felter, hvor du kan indsætte et link, fx til fortegnelse, risikovurdering og lignende.

I alle disse felter skal linket være af typen:

```text
http://
```

eller

```text
https://
```

## GDPR-felter

### Systemets overordnede formål

Her kan du angive systemets overordnede formål.

### Forretningskritisk IT-System

Her kan du angive, om systemet er forretningskritisk med:

- Ja
- Nej
- Ved ikke
- Blank (ikke taget stilling)

### IT-systemet driftes

Her kan du angive, hvordan systemet driftes:

- On-premise
- Eksternt
- Blank (ikke taget stilling)

### Link til fortegnelse

Her kan du indtaste navn og URL til fortegnelse.

### Hvilke typer data indeholder systemet

Her kan du markere hvilke typer data systemet indeholder.

Eksempler:

- Ingen personoplysninger
- Almindelige personoplysninger
- Følsomme personoplysninger
- Straffedomme og lovovertrædelser

Der kan markeres flere typer.

### Hvilke kategorier af registrerede indgår i databehandlingen

Her kan du markere en eller flere kategorier af registrerede, der indgår i databehandlingen.

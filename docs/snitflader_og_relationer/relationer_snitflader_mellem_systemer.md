---
title: Relationer og snitflader mellem systemer
layout: default
nav_order: 1
parent: Snitflader og relationer
---


## Relationer og snitflader mellem IT-systemer

### Baggrund

Det kan være relevant at skabe overblik over hvilke IT-systemer, der er afhængige af hinanden, f.eks. ved at  
det ene system trækker data fra det andet. Dette kan f.eks. være relevant, hvis man ønsker at arbejde  
strategisk med, hvor ens systemer henter CPR- eller andre grunddata fra. Eller hvis man vil se, hvilke  
konsekvenser det vil have at udfase et specifikt it-system.

I Kitos kan man registrere afhængigheder mellem IT-systemer ved at oprette relationer mellem dem evt. med en tilføjelse af hvilken snitflade, relationen virker igennem.

### Definition af relationer og snitflader

Objekterne **Relationer** og **Snitflader** er knyttet til objektet **IT-system** og bruges til at beskrive sammenhænge mellem IT-systemer:

- **Relation**
  - En relation beskriver en sammenhæng mellem to (og kun to) specifikke IT-systemer – et  
    ”anvendersystem” og et ”udstillersystem”. Anvendersystemet anvender data, en service eller  
    en funktionalitet, som udstillersystemet udstiller.
  - Udstillersystemet vil typisk udstille data, service eller funktionaliteten i en snitflade, hvorved  
    relationen går til snitfladen for udstillersystemet. Snitfladen kan knyttes som egenskab på  
    relationen, og en relation kan således have 0 eller 1 snitflade tilknyttet.
<br>
  
- **Snitflade**
  - En snitflade er en måde at binde to IT-systemer sammen. Ofte udgør en snitflade en måde,  
    hvorpå et IT-system udstiller data, som andre IT-systemer kan anvende. IT-systemet  
    udstiller data via snitflader (ex: søg, vis).
  - En snitflade kan også være udtryk for, at et IT-system udstiller handlinger (opret, ret, slet),  
    f.eks. i form af et API.
  - Et IT-system vil typisk både udstille et antal snitflader og anvende et antal snitflader.
  - En snitflade har altid en tilknytning til det IT-system, som udstiller snitfladen.
  - En snitflade har aldrig på forhånd en tilknytning til det IT-system, som er anvender.

På figuren nedenfor er illustreret, at IT-system x udstiller 3 snitflader.

IT-system y anvender Snitflade 1 og 2, hvorved der opstår 2 relationer mellem System x og System y.  
Tilsvarende anvender System z en relation til System x (uden at der er knyttet en snitflade til denne relation).  
Og System z anvender derudover Snitflade 2, hvorved der opstår 2 relationer mellem System x og System z.
``
<br>

<img width="1108" height="731" alt="image" src="https://github.com/user-attachments/assets/fffc5721-1392-4aee-b0b7-f7120b0e7098" />


<br>

## Relationer – Arkitektonisk overblik

Begrebet **relationer** anvendes i KITOS til at beskrive, hvordan to lokale IT-systemer er relateret til hinanden.
<br>
<br>

<div style="margin-bottom: 2rem;">
<img width="1961" height="983" alt="image" src="https://github.com/user-attachments/assets/c3a36144-1ef6-4c06-be77-835594b720ca" />
<div/>

<br>

En relation består altid af:
- Et lokalt **udstillersystem**
- Et lokalt **anvendersystem**

En relation kan udelukkende redigeres fra **anvendersystemets** side.

Det er muligt at oprette flere relationer mellem de samme lokale IT-systemer, hvilket gør det muligt at etablere tovejsbindinger.
<br>


For hver relation kan der:
- Tilføjes en beskrivelse
- Angives en reference, hvis der er behov for det


Derudover kan det angives, hvilken snitflade de to IT-systemer kommunikerer via.  
For at kunne tilføje en snitflade til en relation kræves det, at det logiske IT-system for det lokale udstillersystem udstiller den pågældende snitflade. Dette konfigureres via snitfladebeskrivelsen.

Endeligt er det muligt:
- At beskrive relationens frekvens
- Angive Dataretning
- At angive, hvilken kontrakt relationen eventuelt er omfattet af


## API - Relationer

API dokumentation for relationer kan findes via API Swagger: https://os2web.atlassian.net/wiki/spaces/KITOS/pages/2059796583/Swagger+dokumentation 


---
title: Referencer
layout: default
nav_order: 1
parent: Referencer
---



Vejlending til hvordan man danner en reference fra sit IT-system, kontrakt eller databehandling i Kitos, til et eksternt system, som f.eks et ESDH system eller en almnidelig system reference.

# Vejledning vedr. referencer


## Baggrund

Det kan være meget brugbart via en reference at kunne finde frem til fx et sagsnummer i et ESDH-system, et link til leverandørens hjemmeside eller et link til kontrakten i SBSYS.

Der er mulighed for at tilknytte referencer til:

- Kontrakter
- Systemer
- Databehandling

Referencer kan være teksthenvisninger til fysisk eller elektronisk arkiv, f.eks. ESDH-systemet, eller det kan være URL-henvisninger til ressourcer på inter- eller intranettet.

URL-henvisninger skal starte med enten:

```text
http://
```

eller

```text
https://
```

Desuden er det muligt at tilknytte referencer til ESDH-systemerne:

- SBSYS
- KMD SAG ESDH

Links til disse systemer skal starte med:

```text
SBSYS
sbsyslauncher:
```

```text
KMD SAG ESDH
kmdedhvis:
```

eller

```text
kmdsageraabn:
```

> **Bemærk:**
>
> Der må **IKKE** stå noget foran enten `sbsyslauncher`, `kmdedhvis` eller `kmdsageraabn`.
>
> Hvis det link du får fra dit ESDH-system fx starter med `url:`, skal du fjerne `url:`, når du sætter linket ind i feltet **"URL, hvis dokumenttitel skal virke som link"**.
> 

## Hvor finder du referencer på Systemer, Kontrakter og Databehandling?

Referencer vedrørende Systemer, kontrakter og databehandling finder du under menupunktet **Referencer** i venstremenuen.


<img width="382" height="477" alt="image" src="https://github.com/user-attachments/assets/54b5cd0a-47e1-4e3d-9e1d-e541252154b8" />



## Opret reference på IT-system, Kontrakt eller Databehandling

En reference oprettes på samme måde i system, kontrakt og databehandler modulet, herunder vist et eksempel på et system.

Når du vil oprette en ny reference, trykker du på knappen **Opret reference**.

Her kan du så oprette referencen fx til rettighedshavers hjemmeside eller til kommunens ESDH system.

Bliver referencerne oprettet som URL-reference, bliver dokumenttitlen til et link.

Herunder vises begge typer af referencer:

- Reference oprettet med en URL så titlen bliver til et aktivt link - Markeret med grøn
- Reference oprettet uden URL, blot som en reference til et sags-ID.


<img width="1843" height="566" alt="image" src="https://github.com/user-attachments/assets/4ce64064-964a-4552-a3a8-4d73a2b102bb" />




## Oversigten under referencefanen

I højre side af listen kan du redigere og slette referencer ved at klikke på blyanten eller skraldespanden.
Det er også her du kan angive hvilken reference der skal vises i det lokale kolonneoverblik.

<img width="1680" height="757" alt="image" src="https://github.com/user-attachments/assets/d510a37e-1c94-4f03-9af4-bfd72cc56d62" />


Vær opmærksom på, at der kun kan vises 1 reference i kolonneoverblikket.

Som udgangspunkt vil den første reference, du opretter, være aktiv, altså blive vist på overblikket, og opretter du flere referencer, skal du altså aktivt tage stilling til, hvis der er en anden end den du først oprettede, der skal vises i overblikket.

Vær også opmærksom på, at hvis du sletter den reference, der vises i overblikket, skal du også selv tage stilling til, hvilken anden reference der skal vises.


## Hvordan vises reference og URL-reference på overblikssiderne?

Der kan vises én reference ad gangen på overblikssiden.

Det er feltet **"Dokumenttitel"** fra referencen, der vises i kolonnen **"Lokal reference"**, når det drejer sig om IT-systemer, og i kolonnen **"Reference"**, når det drejer sig om Kontrakter eller Databehandling.

- En URL-reference, er et aktivt link, hvor linket fører til den side, man har tastet ind i feltet **"URL hvis dokumenttitel skal virke som link"**.
- Referencer, hvor der i feltet **"Evt. DokumentID/sagsnr./Anden Reference"** er angivet en værdi, vil på overblikssiderne findes i kolonnen **Dokument ID/Sagsnr.** og vil ikke fungere som et aktivt link.
- Hvis der er et defekt link, så vises der et info ikon med en kort forklaring


<img width="1006" height="446" alt="image" src="https://github.com/user-attachments/assets/92f85c0d-ff45-45e0-b40c-e4e0afa9275e" />




## Referencer fra det fællesoffentlige systemkatalog?

I IT-systemkataloget kan Sekretariatet tilknytte referencer til et IT-system.

Denne reference vises på systemforsiden under fanen "Data fra systemkataloget" og kan ikke ændres.

<img width="1988" height="618" alt="image" src="https://github.com/user-attachments/assets/072aac02-e0af-4b5a-a79e-096d6af57016" />

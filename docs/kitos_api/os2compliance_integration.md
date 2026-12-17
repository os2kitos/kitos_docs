---
title: OS2 Compliance integration
layout: default
nav_order: 4
parent: Kitos Api
---

# Integration mellem OS2compliance og KITOS

*Opdateret sidst: 16.03.26 – Nina B.*

Der er integration på følgende felter mellem KITOS og OS2compliance

## Aktiver

På listevisningen ses et KITOS ikon ud for alle de aktiver der automatisk er overført fra KITOS. Nedenfor er listet de oplysninger der automatisk kommer med aktivet fra KITOS med angivelse af hvor data hentes fra i KITOS

| Fanen Generelt | KITOS | Note |
|---|---|---|
| Systemejer | | • Navnet kan rettes under indstillinger<br>• Der skal under indstilling tages stilling til hvilken rolle der skal hentes fra KITOS |
| Leverandør | | |
| Systemansvarlig | | • Navnet kan rettes under indstillinger<br>• Der skal under indstilling tages stilling til hvilken rolle der skal hentes fra KITOS |
| Beskrivelse | | |
| Driftsansvarlig | | • Navnet kan rettes under indstillinger<br>• Der skal under indstilling tages stilling til hvilken rolle der skal hentes fra KITOS |
| Referencer/links | Systemer → Systemforside → Referencer vedr. systemet<br><br>Systemer → Lokale referencer → Dokumenttitel (Følgende kommer over: Dokumenttitel + URL) | • Der skal under indstillinger tages stilling til hvorfra data skal hentes i KITOS (der er to valgmuligheder |
| Aktiver → Generelt → Kritikalitet (ikon mangler) | Systemer → GDPR → Forretningskritisk IT-System | |
| Kontraktdato | Oplysningen kan hentes 2 steder fra:<br>• Systemer → Kontrakt → Indgået<br>• Kontrakter → Kontraktforside → Gyldig fra | |
| Kontraktophør | Oplysningen kan hentes 2 steder fra:<br>• Systemer → Kontrakt → Udløber<br>• Kontrakter → Kontraktforside → Gyldig til | |
| Opsigelsesvarsel | Kontrakter → Aftalefrister → Opsigelsesfrist (måneder) | |
| Systemet skal arkiveres | Systemer → Arkivering → Arkiveringspligt | |
| Aktiver → Risikovurdering | Systemer → GDPR → Foretaget risikovurdering + Dato for seneste risikovurdering + Hvad viste den seneste risikovurdering? | • Envejs fra OS2compliance til KITOS<br>• Er der foretaget en risikovurdering skal der vælges ”ja” i dropdown<br>• Når der vælges ja kommer der et felt til ”Dato for seneste risikovurdering”, det skal udfyldes med datoen for senest gennemførte risikovurdering<br>• Når der vælges ja, kommer der et felt til ”Hvad viste den seneste risikovurdering?” her skal drop-down udfyldes på følgende måde:<br>○ Lav: grøn<br>○ Mellem: gul<br>○ Høj: orange og rød |
| Aktiver → DPIA | Systemer → GDPR → Gennemført DPIA / Konsekvensanalyse | • Envejs fra OS2compliance til KITOS<br>• Er der foretaget en DPIA skal der vælges ”ja” i drop-down |

## Opsætning af integration

Der er en række opsætningsmuligheder i OS2compliance ift. hvor data skal hentes fra

## Generelle indstillinger

I OS2compliance har du nogle forskellige overordnede handlinger og indstillinger, du kan foretage dig. De generelle indstillinger er placeret samme sted på tværs af hele systemet, hvor nogle virker i det modul du foretager dig handlinger i, f.eks. filtrering eller søgning af dokumenter.

### Rediger Indstillinger

På tværs af hele systemet finder du knappen *”Rediger indstillinger”*, vist som et tandhjul øverst i højre hjørne på siden.

Ved at klikke på ikonet vises et vindue midt på siden med adgang til en række generelle indstillingsmuligheder, der gælder på tværs af systemet.

Bemærk at du kun har adgang til denne funktion, hvis du har administratorrettigheder.


<img width="528" height="537" alt="image" src="https://github.com/user-attachments/assets/dff16d72-23f9-4a5e-917e-b50378baa43e" />

<br>

### Rediger Indstillinger → ”Aktiver”

Denne fane giver mulighed for at tilpasse betegnelser på brugerfelter i modulet aktiver:

1. **”Aktiver”** – Klik på fanen, hvor der vises en række felter til udfyldelse
2. **”Navn for redigerbart brugerfelt systemejer”** – Klik i feltet og indtast den nye betegnelse for systemejer
3. **”Navn for redigerbart brugerfelt systemansvarlig”** – Klik i feltet og indtast den nye betegnelse for systemansvarlig
4. **”Navn for redigerbart brugerfelt driftsansvarlig”** – Klik i feltet og indtast den nye betegnelse for driftsansvarlig
5. **”Gem”** – Klik på knappen nederst for at gemme indtastningen


### Rediger Indstillinger → ”Kitos”

Denne fane giver mulighed for at tilpasse integrationen mellem OS2compliance og Kitos, som bruges til at hente oplysninger fra registreringer i kitos. Her vælges, hvordan bestemte felter skal passe med datafelter i Kitos, så informationer kan overføres korrekt og vises korrekte steder:

1. **”Kitos”** – Klik på fanen, hvor der åbnes en række valglister hvorfra der kan vælges datakilder fra Kitos
2. **”Vælg Systemejer rolle i Kitos”** – Klik i feltet hvor der åbnes en dropdown menu og søgefelt, indtast og vælg den rolle i Kitos, som svarer til systemejer
3. **”Vælg Systemansvarlig rolle i Kitos”** – Klik i feltet hvor der åbnes en dropdown menu og søgefelt, indtast og vælg den tilsvarende rolle Kitos, som skal anvendes til feltet systemansvarlig
4. **”Vælg Driftsansvarlig rolle i Kitos”** – Klik i feltet hvor der åbnes en dropdown menu og søgefelt, indtast og vælg den rolle fra Kitos, som skal anvendes til at udfylde feltet for driftsansvarlig
5. **”Kilde til kontraktophør”** – Klik i feltet hvor der åbnes en dropdown menu, vælg hvor kontraktens udløbsdato skal hentes fra for hhv.: *”Systemer → Kontrakt → Udløber”* eller *”Kontrakt → Kontraktforside → Gyldig til”*
6. **”Kilde til kontraktdato”** – Klik i feltet hvor der åbnes en dropdown menu, vælg hvor kontraktens startdato skal hentes fra for hhv.: *”Systemer → Kontrakt → Indgået”* eller *”Kontrakt → Kontraktforside → Gyldig fra”*
7. **”Aktiver -> kilde til links”** – Klik i feltet hvor der åbnes en dropdown menu, vælg hvilken reference fra Kitos, der skal vises som link under aktiver for hhv.: *”Systemer → Lokale referencer → Dokumenttitel”* eller *”Systemer → systemforside → Referencer vedr. systemet”*
8. **”Gem”** – Klik på knappen nederst for at gemme valg og aktivere integrationen.

<br>

<img width="534" height="660" alt="image" src="https://github.com/user-attachments/assets/e7b35c17-1ced-4140-aed5-a99ac38d20cd" />


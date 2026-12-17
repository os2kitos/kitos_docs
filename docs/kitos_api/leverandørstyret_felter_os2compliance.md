---
title: Leverandørstyret felter - OS2Compliance
layout: default
nav_order: 7
parent: Kitos Api
---

# Leverandørstyrede felter i KITOS - OS2Compliance guide

*Sidst opdateret: 30.10.2026*  
- Kitos PO: (miol@balk.dk)


## Introduktion

Start med at kontakte jeres ISMS-leverandør OS2Compliance og forhør om muligheden for opsætning af integrationen.

I KITOS er der indført et **Supplier-begreb**, som gør det muligt for ISMS-leverandøren **OS2Compliance** via feltbaseret autorisation, at sende PUSH data til KITOS.
Kommunen kan vælge at gøre OS2Compliance til **masterdatakilde** for udvalgte felter. Når OS2Compliance er valgt som master, bliver de pågældende felter låst for redigering i KITOS.

### Hvilke felter understøttes?

Pr. 30.10.2026 omfatter integrationen følgende felter:

**Databehandlingsmodulet – Tilsynsfanen**
- Gennemført tilsyn (Ja/Nej)
- Dato for gennemført tilsyn
- Bemærkninger til tilsyn
- Link til tilsynsrapport (nyt felt i KITOS)

**IT-systemmodulet – Systemforsiden**
- Forretningskritisk system (kritikalitet)
- Benyttes der AI?

**GDPR-fanen**
- Hvad viste seneste risikovurdering?

---

## Opsætning i KITOS

### 1. Åbn ISMS-leverandør

Som **Lokal Admin** skal du:

1. Logge ind i KITOS.
2. Åbne menuen **Lokal admin**.
3. Vælge **ISMS-leverandør**.


<img width="1911" height="614" alt="image" src="https://github.com/user-attachments/assets/6a5d33ca-cb66-4a6d-80ea-c899b386ef23" />

<br>

### 2. Tilføj OS2Compliance som leverandør

1. Klik på den blå **+ TILFØJ**-knap.
2. Vælg **OS2Compliance** fra listen over leverandører.
3. Bekræft tilføjelsen.


<img width="1882" height="688" alt="image" src="https://github.com/user-attachments/assets/cb169cfb-257a-427d-9331-72aca977c388" />
<br>

Når OS2Compliance er valgt, kan kommunen konfigurere, hvilke felter der skal udveksles data på.

### 3. Indstil felter

Klik på **Indstil felter**.


<img width="1886" height="813" alt="image" src="https://github.com/user-attachments/assets/1b4942eb-40cd-407a-9308-16ee98d8e662" />

<br>


For hvert felt kan du vælge mellem tre indstillinger:

| Indstilling | Betydning |
|---|---|
| **Leverandør** | Feltet styres af OS2Compliance og låses for redigering i KITOS. |
| **Kommune** | Feltet styres og vedligeholdes af kommunen i KITOS. |
| **Delt** | Feltet kan redigeres i både OS2Compliance og KITOS. |

> **OBS! Delt adgang anbefales kun som en midlertidig løsning**, hvis integrationen fejler, og kommunen har behov for at redigere et låst felt.
>
> Når et felt kan redigeres i to systemer, øges risikoen for dårlig datakvalitet og uklar dataansvarlighed.

**Bemærk:** Når indstillingen for et felt ændres, bevares de eksisterende data i KITOS.



## Dokumentation

*Leverandørstyret felter i Kitos*

[Vejledning til leverandør-tildelte felter](https://os2web.atlassian.net/wiki/spaces/KITOS/pages/3590684675/Vejledning+til+leverand+r-tildelte+felter)

API Swagger

[https://kitos.dk/swagger/ui/index](https://kitos.dk/swagger/ui/index)

## Leverandør henvendt

OS2Compliance er i KITOS oprettet som et "interessefællesskab" og har sin egen organisation i KITOS.

Til denne organisation skal der knyttes en API-bruger, som kan sende data til de kommuner, der har valgt OS2Compliance som ISMS-leverandør i KITOS.

Der skal derfor ikke oprettes en API-bruger i hver enkelt kommune. Kommunen skal blot angive **OS2Compliance** som sin ISMS-leverandør i KITOS.

### Det betyder:

- ✅ Ingen lokal API-bruger skal oprettes i den enkelte kommune.
- ✅ Kommunen skal alene vælge **OS2Compliance** under **LOKAL ADMIN → ISMS-leverandør**.
- ✅ OS2Compliance kan herefter sende data direkte til kommunens KITOS.

### Hvordan sikres det, at OS2Compliance skriver til de rigtige kommuner?

OS2Compliance er ansvarlig for at sende data til de korrekte kommuner via kommuneID. 
KITOS validerer, at kommunen har valgt OS2Compliance som ISMS-leverandør, før de leverandørstyrede felter kan opdateres. 
Dermed modtager hver kommune kun sine egne data.

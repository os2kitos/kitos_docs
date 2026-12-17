---
title: Leverandørstyret felter - CERIVO
layout: default
nav_order: 4
parent: Kitos Api
---


# Leverandørstyrede felter i KITOS - Cerivo guide

*Sidst opdateret: 30.10.2026*  
- Kitos PO: (miol@balk.dk)
- Cerivo support: support@cerivo.com

  
## Baggrund

I KITOS er der indført et **Supplier-begreb**, som gør det muligt for ISMS-leverandøren **CERIVO** at sende data til KITOS.

Kommunen kan vælge at gøre CERIVO til **masterdatakilde** for udvalgte felter. Når CERIVO er valgt som master, bliver de pågældende felter låst for redigering i KITOS.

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

### 2. Tilføj CERIVO som leverandør

1. Klik på den blå **+ TILFØJ**-knap.
2. Vælg **CERIVO** fra listen over leverandører.
3. Bekræft tilføjelsen.


<img width="1882" height="688" alt="image" src="https://github.com/user-attachments/assets/cb169cfb-257a-427d-9331-72aca977c388" />
<br>

Når CERIVO er valgt, kan kommunen konfigurere, hvilke felter der skal udveksles data på.

### 3. Indstil felter

Klik på **Indstil felter**.


<img width="1886" height="813" alt="image" src="https://github.com/user-attachments/assets/1b4942eb-40cd-407a-9308-16ee98d8e662" />

<br>


For hvert felt kan du vælge mellem tre indstillinger:

| Indstilling | Betydning |
|---|---|
| **Leverandør** | Feltet styres af CERIVO og låses for redigering i KITOS. |
| **Kommune** | Feltet styres og vedligeholdes af kommunen i KITOS. |
| **Delt** | Feltet kan redigeres i både CERIVO og KITOS. |

> **OBS! Delt adgang anbefales kun som en midlertidig løsning**, hvis integrationen fejler, og kommunen har behov for at redigere et låst felt.
>
> Når et felt kan redigeres i to systemer, øges risikoen for dårlig datakvalitet og uklar dataansvarlighed.

**Bemærk:** Når indstillingen for et felt ændres, bevares de eksisterende data i KITOS.

---

## Opsætning i CERIVO

Opsætningen i CERIVO foretages af leverandøren.

Kontakt CERIVO Support: [support@cerivo.com](mailto:support@cerivo.com)

En bruger med **CS-rollen** i CERIVO kan aktivere funktionen: **Push data into Kitos**

Når funktionen er aktiveret, kan CERIVO sende data til KITOS.



<img width="1334" height="393" alt="image" src="https://github.com/user-attachments/assets/60d765eb-acbb-4202-b361-03f219aa3401" />

<br>

---

## Hvilke data overføres?

### Tilsyn

#### I CERIVO 

Gennemførte tilsynsopgaver i CERIVO overføres til KITOS med:

- Dato
- Bemærkninger
- Oplysning om gennemført tilsyn

For at tilsynet kan overføres, skal opgaven:

1. Være af typen **Tilsyn**.
2. Have status **Udført**.


<img width="1066" height="581" alt="image" src="https://github.com/user-attachments/assets/8cd8374a-117a-4cac-8a42-1f5d157c52ed" />


#### I KITOS

Gennemført tilsyn registreres i **Tilsynsfanen** under Databehandlingsmodulet.

Oplysningen vises desuden i kolonneoverblikket som **Ja/Nej**.


<img width="1598" height="398" alt="image" src="https://github.com/user-attachments/assets/3d1fc36d-620f-4639-a40c-2e97fe9bf7e8" />

<br>

---

### Kritikalitet og anvendelse af AI

#### I CERIVO (Wired Relations)

På systemsiden i CERIVO registreres:

- Systemets kritikalitet
- Om systemet anvender AI-teknologi


<img width="1320" height="697" alt="image" src="https://github.com/user-attachments/assets/59bfe50d-0e82-4c3d-88f6-525d73a12c80" />

<br>

#### I KITOS

Oplysningerne vises i KITOS:

- **Forretningskritisk IT-system:** Registreres på systemet.
- **Indeholder AI-teknologi:** Vises på systemforsiden med værdierne Ja/Nej.

Oplysningerne kan desuden indgå i relevante overblik og udtræk.



<img width="1889" height="643" alt="image" src="https://github.com/user-attachments/assets/848db4ec-588d-4a9a-b12f-81d5ecff4fe8" />

<br>

---

### Risikovurdering

#### I CERIVO (Wired Relations)

Den seneste risikovurdering vises under fanen **Risikovurderinger** på systemets detaljeside.

Risikovurderingen angives med tal og farvekoder:

- **Rød:** Høj risiko
- **Gul:** Mellem risiko
- **Grøn:** Lav risiko


<img width="1322" height="708" alt="image" src="https://github.com/user-attachments/assets/54fb323e-e4f4-4e9c-b8c7-8f8071261abe" />

<br>


#### I KITOS

Resultatet af den seneste risikovurdering vises under **GDPR-fanen** i feltet:

**Hvad viste den seneste risikovurdering?**

Mulige værdier:

- Lav risiko
- Mellem risiko
- Høj risiko


<img width="1554" height="560" alt="image" src="https://github.com/user-attachments/assets/d557a4dc-ee94-41c8-b997-1c494ec2d5d7" />

<br>

---

## Yderligere dokumentation

- [Vejledning til leverandørtildelte felter i KITOS](https://os2web.atlassian.net/wiki/spaces/KITOS/pages/3590684675/Vejledning+til+leverand+r-tildelte+felter)
- [KITOS API Swagger](https://kitos.dk/swagger/ui/index)




## Leverandør henvendt

CERIVO er oprettet med sin egen organisation i KITOS.

Til denne organisation skal der knyttes en API-bruger, som kan sende data til de kommuner, der har valgt Cerivo som ISMS-leverandør i KITOS.

Der skal derfor ikke oprettes en API-bruger i hver enkelt kommune. Kommunen skal blot angive **Cerivo** som sin ISMS-leverandør i KITOS.

### Det betyder:

- ✅ Ingen lokal API-bruger skal oprettes i den enkelte kommune.
- ✅ Kommunen skal alene vælge **Cerivo** under **LOKAL ADMIN → ISMS-leverandør**.
- ✅ Cerivo kan herefter sende data direkte til kommunens KITOS.

### Hvordan sikres det, at Cerivo skriver til de rigtige kommuner?

Cerivo er ansvarlig for at sende data til de korrekte kommuner via kommuneID. 
KITOS validerer, at kommunen har valgt Cerivo som ISMS-leverandør, før de leverandørstyrede felter kan opdateres. 
Dermed modtager hver kommune kun sine egne data.
### Support

**KITOS:** [info@kitos.dk](mailto:info@kitos.dk)

**CERIVO:** [support@cerivo.com](mailto:support@cerivo.com)

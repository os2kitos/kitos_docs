---
title: ISMS Ansvarlig
layout: default
nav_order: 4 
parent: Kitos Api
---


Vejledning til funktionen *ISMS Ansvarlig* i Lokal Admin menuen.
ISMS-ansvarlig er en integrationsrolle en leverandør kan få tilknyttet, så leverandøren kan PUSHE data ind til Kitos. Der er altså tale om en integration som sender data et eksternt system til KITOS.


## Indhold
1. ISMS-Ansvarlig i Kitos
    - Supplier begrebet
    - Udvalgte felter der kan modtages data på
2. Vejledning
    - Hvad skal jeres ISMS-Leverandør gøre?

---

## 1. ISMS-Leverandører i Kitos

### 1.1 Supplier begrebet
Der er i Kitos indført en ny **”Supplier”** rettighed, som via feltbaseret autorisation, kan give rettigheder til en udvalgt ISMS-leverandør til at være *master* på udvalgte felter i Kitos.  
Dette betyder, at en Kitos-kommune kan vælge at modtage data fra sin ISMS-leverandør på udvalgte felter, som dermed bliver låst for redigering i Kitos.  

Denne funktionalitet kan bruges af alle kommuner sammen med alle leverandører, som er oprettet som organisation i Kitos.  

---

### 1.2 Udvalgte felter der kan modtages data på pr. 03.11.25
Kommunerne har defineret en pulje af felter, som denne integration åbner op for, hvis man følger nedenstående flow.  


**Felter det omhandler:**
- **Databehandlermodul – Tilsynsfanen**
    - Gennemført tilsyn: ja/nej
   Tilsyn: dato (dd.mm.åååå)
    - Bemærkninger til tilsyn
    - Link til tilsynsrapport *(nyt felt i Kitos)*
- **GDPR-fanen**
    - Forretningskritisk system (Kritikalitet) *(nyt felt i Kitos)*
    - Hvad viste seneste risikovurdering
- **Kitos system modul – Forsiden**
    - Benyttes der AI

---

## 2. Vejledning
Som **Kitos Lokal admin** skal du:
1. Gå i **”Lokal admin”** menuen.
2. Vælg **”ISMS-leverandør”**.
<img width="1902" height="700" alt="ISMS-supplier" src="https://github.com/user-attachments/assets/04842d29-1544-4ee3-ab25-10450467d087" />

<br>
<br>

3. Klik på den blå **+TILFØJ** knap og vælg din ISMS-Leverandør fra listen.  
   - Hvis din ISMS-Leverandør **ikke** er på listen, skal I skrive til info@kitos.dk, så vi give leverandøren "Supplier rettigheden".

<img width="1858" height="785" alt="image" src="https://github.com/user-attachments/assets/5eade950-9ee2-40d4-886e-16e363fdeaeb" />

<br>
<br>

4. Når der er valgt en leverandør, kan felter der skal udveksles data på efterfølgende indstilles - Klik på "Indstil felter".


<img width="1537" height="893" alt="image" src="https://github.com/user-attachments/assets/bd237c02-cde4-4da0-b5bc-f7a69f26c1a9" />

<br>
<br>


### Indstilling af felter
Her kan der vælges om de specifikke felter skal
- Styres af ISMS leverandøren – Felt låses i Kitos
- Styres af kommunen - Data hentes ikke fra leverandøren
- Delt adgang - Delt adgang betyder feltet kan redigeres i begge systemer.
OBS! Delt adgang anbefales KUN som indstilling, for at få adgang til et låst ved en leverandør hvor integrationen
fejler. Når et felt kan redigeres to steder, giver det en dårlig governance med risiko for lav datakvalitet.
Når der ændres indstilling for et felt, bevares data i Kitos systemet.


Når leverandøren er tilføjet som "ISMS Ansvarlig", vises den på listen herunder. 
Leverandøren har nu tilladelse til at skrive ind i de udvalgte felter.



<img width="1899" height="818" alt="ISMS-3" src="https://github.com/user-attachments/assets/62bc6697-8747-4dfb-8bd3-a9d468b4f4ff" />



---

### Sletning eller afbrydelse af integration
Det er også her, man sletter/afbryder integrationen med leverandøren ved at trykke på **slet-ikonet (skraldespanden)**.

**Hvad sker der, når forbindelsen brydes og genetableres?**
- Hvis forbindelsen brydes, bevares data i Kitos, men felterne låses op for redigering i Kitos.
-  Ved genetablering deaktiveres felter igen i Kitos og styres af den udvalgte ISMS-Leverandør

**Sådan ser et låst felt ud i Kitos:**  
<img width="1866" height="488" alt="ISMS4" src="https://github.com/user-attachments/assets/0ec42cd8-eda3-4d6a-a049-e1f7d22d8a00" />


Sidste skridt er at kontakte jeres ISMS-Leverandør og fortælle, at I ønsker denne integration sat op.

---

## 2.1 Hvad skal jeres ISMS-Leverandør gøre?
- Sidste skridt er at kontakte jeres ISMS-Leverandør og fortælle, at I ønsker denne integration sat op.  
    - **Dokumentation til leverandør:**  
      [https://os2web.atlassian.net/wiki/spaces/KITOS/pages/3185967112/13.4.0](https://os2web.atlassian.net/wiki/spaces/KITOS/pages/3185967112/13.4.0)
- Jeres ISMS-Leverandør skal være oprettet som organisation i Kitos.  
    - Er de ikke oprettet, skal de henvende sig til Kitos sekretariatet og bede om oprettelse: info@kitos.dk
- ISMS-Leverandøren skal oprette en **API-Bruger** i sin organisation i Kitos.  
    - Det er denne API-bruger, som styrer integrationen for de kommuner, som har valgt den givne ISMS-leverandør i **LOKAL ADMIN-menuen**.

<br> 
Senest opdateret: 03.11.25 – Kitos PO: miol@balk.dk

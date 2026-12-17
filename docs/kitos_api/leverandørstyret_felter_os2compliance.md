# Vejledningen til Supplier begrebet i forbindelse med ISMS-Leverandøren OS2Compliance

*Kitos PO: miol@balk.dk – 02.09.2026*

Start med at kontakte jeres ISMS-leverandør OS2Compliance og forhør om muligheden for opsætning af integrationen.

Der er I Kitos indført et nyt ”Supplier” begreb som kan give OS2Compliance ”Master” rettighed på udvalgte felter i Kitos. Det betyder en Kitos kommune, kan vælge at modtage data fra OS2Compliance på udvalgte felter, som dermed bliver låst for redigering i Kitos.

På sigt er visionen at videreudvikle funktionaliteten, så man som kommune selv kan udvælge specifikke felter, men samspillet pr. d.d. er på en gruppe af felter ”alt eller intet”.

Pr. 03.11.25 omhandler det følgende felter:

- *Databehandlermodul - Tilsynsfanen - gennemført tilsyn; ja/nej*
- *Databehandlermodul - Tilsynsfanen - gennemført tilsyn; dato dd.mm.åååå*
- *Databehandlermodul - Tilsynsfanen - Bemærkninger til tilsyn*
- *Databehandlermodul - Tilsynsfanen - Link til tilsynsrapport – Nyt felt i Kitos*
- *GDPR-fanen - Forretningskritisk system (Kritikalitet) – Nyt felt i Kitos*
- *GDPR-fanen - Hvad viste seneste risikovurdering*
- *Kitos system modul - Forsiden - Benyttes der AI*

## Sådan aktiveres integrationen i Kitos

Kommunerne vælger deres ISMS-Leverandør under LOKAL ADMIN menuen i fanen ISMS leverandør.

*LOKAL ADMIN → ISMS-leverandør → Tilføj*

```text
[INDSÆT BILLEDE HER]
```

Når der klikkes tilføj får kommunen mulighed for at vælge OS2Compliance. Her vises også et overblik over hvilke Kitos felter der låses og som ISMS-leverandøren bliver MASTER på.

Når OS2Compliance er valgt, låses felterne med det samme og OS2Compliance har mulighed for at skrive ind i felterne, uden de behøver at oprette en API-Bruger i din kommune. Kontakt herefter OS2Compliance og bed dem om at sende data til jeres Kitos.

## Hvilke data overføres?

### Gennemført tilsyn

Registreres i tilsynsfanen og vises i kolonneoverblikket som ja/nej i Databehandler modulet.

```text
[INDSÆT BILLEDE HER]
```

### Anvendelse af AI

Systemforsiden

```text
[INDSÆT BILLEDE HER]
```

### Kritikalitet

GDPR fanen

```text
[INDSÆT BILLEDE HER]
```

### Risikovurdering

GDPR fanen

```text
[INDSÆT BILLEDE HER]
```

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

OS2Compliance er ansvarlig for at sende data til de korrekte kommuner via kommuneID. KITOS validerer, at kommunen har valgt OS2Compliance som ISMS-leverandør, før de leverandørstyrede felter kan opdateres. Dermed modtager hver kommune kun sine egne data.

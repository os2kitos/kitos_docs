---
title: Vejledning til databehandling modulet
layout: default
nav_order: 1
parent: Databehandling modulet
---
 
Her kan du se en vejledning til hvordan du kommer igang med intrgrationen til FK Organisation
---
title: Vejledning til databehandlingsmodulet
layout: default
---

# Databehandlingsmodulet

*Opdateret: 10.07.2023*

## Baggrund

Alle data vedrørende databehandling og databehandleraftaler er samlet i et selvstændigt modul.

Oplysninger om databehandling eller databehandleraftaler skal lige som resten af informationerne i Kitos, styrke overblikket over kommunernes IT-system portefølje og kontrakter samt relevante og relaterede GDPR informationer.

Databehandlingsmodulet løser ikke GDPR compliance-rollen, men komplimenterer den forretningsmæssige værdi, kommunen har med overblik over jeres IT portefølje.

Andre GDPR-mæssige informationer ligger stadig under IT systemers GDPR fane, da de knytter sig direkte til de personoplysninger, der behandles i IT systemet.

Udgangspunktet er, at det bliver muligt at knytte en databehandleraftale til en kontrakt og til et, flere eller ingen IT-systemer.

Det nye modul giver mulighed for at opbevare oplysninger om det databehandler-forhold, der knytter sig til en kontrakt / IT system(er) - hvorvidt der skal indgås en databehandleraftale, er den indgået, hvem er leverandøren, benyttes underdatabehandlere, hvor hostes data, overføres data til 3. lande samt felter vedrørende tilsyn med databehandlere.

For at kunne oprette eller redigere registreringer i Databehandlingsmodulet skal man have rollen Kitos Lokaladmin, Kontraktadmin eller Systemadmin.

## Databehandling

1. Der oprettes en registrering om databehandling ved at klikke på **Opret registrering**.

<!-- INDSÆT BILLEDE: Oversigt over databehandlingsmodulet og knappen Opret registrering -->

2. Navngiv din registrering/databehandleraftale.

<!-- INDSÆT BILLEDE: Oprettelse og navngivning af databehandlingsregistrering -->

Klik **Gem** eller **Gem og gå til registrering** for at komme til forsiden af databehandlingen.

## Databehandling - forsiden

Menuen på forsiden:

<!-- INDSÆT BILLEDE: Menuen i databehandlingsmodulet -->

### Navn

Er fuldt med fra oprettelsen af denne registrering.

### Sidst redigeret: Bruger og Sidst redigeret: Dato

Disse felter er visningsfelter, der angiver hvem der sidst har redigeret i registreringen og hvornår.

### Status

Dette felt er et visningsfelt, der viser om databehandlingen har status aktiv eller ikke aktiv.

En databehandlerregistrering har status aktiv, såfremt der ikke er registreret en kontrakt under Kontraktfanen. Eller at der er registreret en kontrakt under Kontrakt-fanen og denne har status Gyldig.

En databehandlerregistrering har status ikke-aktiv, såfremt der er registreret en kontrakt under Kontrakt-fanen, som har status ikke-gyldig.

Hvis databehandlerregistreringen har status ikke-aktiv, kan man ved at trykke på den lille firkant til højre i status-feltet se en forklaring på, hvorfor databehandlerregistreringen har status ikke-aktiv.

### Dataansvarlig

Hvem er den dataansvarlige? – regulerer om der skal indgås en databehandleraftale.

### Databehandleraftale indgået

- **Ja:** DBA er indgået.
- **Nej:** DBA er ikke indgået – endnu.
- **Ikke relevant:** Der skal ikke indgås en DBA, og der behøves herefter ikke udfyldt flere felter i modulet.

### Bemærkning

Vedrørende databehandler-konstruktionen.

### Overførsel til usikre 3. lande

- **Ja:** Der overføres persondata til usikre 3. lande.
- **Nej:** Der overføres ikke persondata til usikre 3. lande.

### Overførselsgrundlag

Hvad er overførselsgrundlaget for aftalen.

### Databehandler

Hvem er databehandleraftalen indgået med?

Vælg fra listen over leverandører. Du kan søge på navn og på CVR-nr.

### Underdatabehandlere

Her kan du angive, om der er underdatabehandlere koblet til denne databehandlerregistrering – angivet med værdierne ja/nej/blank.

Hvis du har valgt **Ja**, åbner der i en pop-up mulighed for at registrere:

- Underdatabehandler (her kan du søge på navn eller CVR-nr.)
- Overførselsgrundlag
- Om der sker overførsel til usikkert 3. land
- Hvilket land der i givet fald er tale om

## Fanen IT-systemer

Her tilknyttes det eller de IT-systemer, som databehandleraftalen vedrører.

Det er muligt efterfølgende at klikke på det valgte IT-system og komme direkte frem til IT-systemets forside.

Ved klik på tilbageknappen i browseren kommer man retur til databehandleregistreringen.

## Fanen IT-kontrakter

Her kan man se om der er en kontrakt tilknyttet til databehandlingsregistreringen.

Det er muligt at klikke og komme direkte over på kontraktens forside.

Ved klik på tilbageknappen i browseren kommer man retur til databehandleregistreringen.

Selve tilknytningen mellem en kontrakt og en registrering i Databehandlingsmodulet sker under kontrakten i Kontraktmodulet.

Man kan vælge, om man vil markere om en kontrakt skal være afgørende for, om en databehandlerregistrering skal have status aktiv/ikke-aktiv.

<!-- INDSÆT BILLEDE: Valg af kontrakt som afgørende for databehandlingens status -->

Hvis man her vælger, at en kontrakt skal afgøre om databehandlerregistreringen skal have status aktiv/ikke-aktiv, så vil databehandlerregistreringen få status aktiv, såfremt den markerede kontrakt er gyldig.

Hvis den markerede kontrakt ikke er gyldig, vil databehandlerregistreringen få status ikke-aktiv.

**Bemærk:** Hvis man **ikke** vælger, at en kontrakt skal afgøre om databehandlingen er aktiv, vil databehandlerregistreringens status være aktiv.

Databehandlingens status kan ses i feltet **Status** på fanen Forsiden samt i kolonnen **Status (Markeret kontrakt)** på overblikssiden.

## Fanen Tilsyn

### Tilsynsmulighed

Hvilken type revisionsrapport modtager kommunen fra databehandleren kombineret med hvilke yderligere tilsyn kommunen kan gøre sig.

### Bemærkning

Til tilsyn generelt.

### Tilsynsinterval

Hvor ofte skal tilsyn med databehandleren gennemføres?

Eksempelvis:

- Halvårligt
- Årligt
- Hvert andet år

### Bemærkning

Bemærkning til tilsynsintervallet.

### Planlagt tilsyn

Her kan du indsætte dato for et kommende planlagt tilsyn.

### Gennemført tilsyn

Ja eller Nej.

### Bemærkning

Bemærkning til om der er gennemført tilsyn.

### Registrering af gennemførte tilsyn

Vælger du **Ja** i Gennemført tilsyn, kan du oprette data vedrørende tilsyn:

- Dato for seneste tilsyn
- Eventuelle bemærkninger til tilsynet

Du kan oprette flere tilsyn med tilhørende dato og bemærkning.

**Bemærk:** Hvis du har valgt Ja i Gennemført tilsyn og oprettet tilsyn, og du så ændrer Ja til Nej eller blank, så slettes de tilsyn, du måtte have oprettet.

### Referencer til tilsynsrapporter

Under Referencer er det muligt at linke til selve revisionsrapporten og til den tilsynsrapport kommunen har gennemgået for databehandleren.

Det er muligt at oprette lige så mange links eller referencer man ønsker, hvilket giver mulighed for at vise tidligere års tilsynsrapporter og dermed vise historikken omkring tilsyn af DBA.

## Databehandlingsroller

<!-- INDSÆT BILLEDE: Tilknytning af databehandlingsroller -->

Der er p.t. oprettet en række roller, som kan anvendes.

Sekretariatet kan oprette flere roller hvis nødvendigt.

Så mangler du en rolle, der passer til din kommune, kan du skrive til [info@kitos.dk](mailto:info@kitos.dk) – så får vi den oprettet asap.

Du kan tilknytte en rolle og vælge den person i din organisation, der er ansvarlig - på samme måde, som du tilknytter roller i de øvrige moduler i Kitos.

## Advis

Advis oprettes som i de andre moduler.

Se særskilt vejledning om oprettelse af adviser.

## Referencer

Referencer fungerer som i de andre moduler.

Se særskilt vejledning om oprettelse af referencer.



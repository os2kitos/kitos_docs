---
title: Introduktion databehandling modulet
layout: default
nav_order: 1
parent: Databehandling modulet
---
 

# Databehandlingsmodulet

*Opdateret: 15.12.2026 af ANH1*

## Baggrund
Alle data vedrørende databehandling og databehandleraftaler er samlet i et selvstændigt modul.
I dette modul kan man knytte en databehandleraftale til en kontrakt og til et, flere eller ingen IT-systemer.
Modulet supplerer GDPR fanen under den lokale systemportefølje.
Oplysninger om databehandling eller databehandleraftaler skal lige som resten af informationerne i Kitos, styrke overblikket over kommunernes IT-systemportefølje og kontrakter samt relevante og informationer relateret til GDPR.
<br>
Databehandlingsmodulet kan ikke erstatte et ISMS-system (Information Security Management System). For integration mellem Kitos og jeres ISMS-system se vejledningen ”ISMS-leverandører i Kitos”.
For at kunne oprette eller redigere registreringer i Databehandlingsmodulet skal man have rollen Kitos Lokaladmin, Kontraktadmin eller Systemadmin.
<br>

## Ny registrering i modulet Databehandling
Der oprettes en registrering om databehandling ved at klikke på Opret registrering.
Navngiv din registrering/databehandleraftale.
<br>
> **[Billede indsættes her]**

<br>
Klik Gem eller Gem og gå til registrering for at komme til forsiden af databehandlingen.
## Databehandling – fanen ”Forside”
Gennemgang af felter på forsiden:
<br>
### Feltet ”Navn”

Er fulgt med fra oprettelsen af denne registrering.
<br>
### Feltet ”Dataansvarlig”
Hvem er den dataansvarlige? – regulerer om der skal indgås en databehandleraftale. Det er eks. muligt at vælge ”Kommune er selv dataansvarlig”.
### Feltet ”Dataansvarlig bemærkning”
Bemærkninger vedrørende databehandler-konstruktionen.
### Feltet ”Status”
Dette felt er et visningsfelt, der viser om databehandlingen har status aktiv eller ikke aktiv.
En databehandlerregistrering har status aktiv, såfremt der ikke er registreret en kontrakt under Kontraktfanen. Eller at der er registreret en kontrakt under Kontrakt-fanen og denne har status Gyldig.
En databehandlerregistrering har status ikke-aktiv, såfremt der er registreret en kontrakt under Kontrakt-fanen, som har status ikke-gyldig.
Hvis databehandlerregistreringen har status ikke-aktiv, kan man ved at trykke på den lille firkant til højre i status-feltet se en forklaring på, hvorfor databehandlerregistreringen har status ikke-aktiv.
### Felterne ”Sidst redigeret: Bruger” og ”Sidst redigeret: Dato”
Disse felter er visningsfelter, der angiver hvem der sidst har redigeret i registreringen og hvornår. De udfyldes automatisk når der foretages ændringer.
### Afkrydsningsboks ”Gennemtving deaktivering”
Anvendes til at sikre deaktivering.
### Feltet ”Ansvarlig organisationsenhed”
Vælg ansvarlig enhed. Tilgængelige enheder hentes fra organisationsmodulet.
### Feltet ”Databehandleraftale indgået”
- Ja: DBA er indgået.
- Nej: DBA er ikke indgået – endnu.
- Ikke relevant: Der skal ikke indgås en DBA, og der behøves herefter ikke udfyldt flere felter i modulet.
### Feltet "Dato for indgåelse af databehandleraftale"
Her skrives dato.
### Feltet "Databehandleraftale bemærkning"
Dette er et felt med plads til korte interne noter som kan være relevante i det fremtidige arbejde.
### Rubrikken overførselsgrundlag
Her anføres overførselsgrundlaget for aftalen. Der kan vælges imellem:
- Ikke relevant
- EU-US Data Privacy Framework
- EU's standard kontrakt/standard
- Contract clauses 2022
- Privacy Shield
- Andet
- Intet
- Binding coporate rules/BCR
- EU og EØS
### Rubrikken "Databehandler"
Hvem er databehandleraftalen indgået med?
Vælg fra listen over leverandører i Kitos. Du kan søge på navn og på CVR-nr.
Hvis leverandøren skal tilføjes skal du oprette den via sekretariatet.
### Rubrikken "Underdatabehandlere"
Her kan underdatabehandlere tilføjes.
Tryk på "Tilføj underdatabehandler".
Der åbnes herefter en pop-up med mulighed for at registrere:
- Underdatabehandler (her kan du søge på navn eller CVR-nr.)
- Overførselsgrundlag
- Om der sker overførsel til usikkert 3. land (Ja eller nej)
- Hvilket land der i givet fald er tale om
> **[Billede indsættes her]**
## Fanen IT-systemer
Her tilknyttes det eller de IT-systemer, som databehandleraftalen vedrører.
Det er muligt efterfølgende at klikke på det valgte IT-system og komme direkte frem til IT-systemets forside.
Ved klik på tilbageknappen i browseren kommer man retur til databehandleregistreringen.
> **[Billede indsættes her]**
## Fanen IT-kontrakter
Her kan man se om der er en kontrakt tilknyttet til databehandlingsregistreringen.
Det er muligt at klikke og komme direkte over på kontraktens forside.
Ved klik på tilbageknappen i browseren kommer man retur til databehandleregistreringen.
Bemærk at selve tilknytningen mellem en kontrakt og en databehandlingsregistrering skal udføres under kontrakten i Kontraktmodulet. Derefter vil den blive vist her i Databehandlermodulet.
Man kan vælge, om man vil markere om en kontrakt skal være afgørende for, om en databehandlerregistrering skal have status aktiv/ikke-aktiv.
Hvis man her vælger, at en kontrakt skal afgøre om databehandlerregistreringen skal have status aktiv/ikke-aktiv, så vil databehandlerregistreringen få status aktiv, såfremt den markerede kontrakt er gyldig.
Hvis den markerede kontrakt ikke er gyldig, vil databehandlerregistreringen få status ikke-aktiv.
Bemærk: Hvis man ikke vælger, at en kontrakt skal afgøre om databehandlingen er aktiv, vil databehandlerregistreringens status være aktiv.
Databehandlingens status kan ses i feltet Status på fanen Forsiden samt i kolonnen Status (Markeret kontrakt) på overblikssiden.
## Fanen Tilsyn
### Feltet "Tilsynsinterval"
Hvor ofte skal tilsyn med databehandleren gennemføres?
Eksempelvis:
- Halvårligt
- Årligt
- Hvert andet år
### Feltet " Bemærkninger til interval"
Bemærkning til tilsynsintervallet.
### Feltet " Planlagt tilsyn"
Her kan du indsætte dato for et kommende planlagt tilsyn.
### Feltet " Bemærkning"
Til tilsyn generelt.
### Rubrikken " Tilsynsmulighed"
Hvilken type revisionsrapport modtager kommunen fra databehandleren.
Bemærk at hvis kommunen er medlem af Det fælleskommunale Databehandlersekretariat, DBS, så bør I sætte jer særskilt ind den tekniske understøttelse af samspillet mellem OS2 Kitos og DBS.
### Rubrikken "Gennemførte og kommende tilsyn"
Gennemførte og kommende tilsyn
Her kan du oprette data vedrørende tilsyn. Bemærk at der kan tilføjes flere tilsyn.
Klik "Opret tilsyn".
Herefter åbnes en pop up med følgende felter:
> **[Billede indsættes her]**
### Feltet "Link til tilsynsrapport"
Her er det muligt at linke til selve revisionsrapporten og til den tilsynsrapport kommunen har gennemgået for databehandleren.
Det er muligt at oprette lige så mange links eller referencer man ønsker, hvilket giver mulighed for at vise tidligere års tilsynsrapporter og dermed vise historikken omkring tilsyn af DBA.
### Feltet " Dato"
Angiver dato bagud eller frem i tid.
Bemærk at feltet slår igennem i kolonneoverblikket og udtræk på feltet "Gennemført tilsyn Ja/Nej".
### Feltet "Tilsynsmulighed"
Her kan tilføjes én eller flere. Bemærk at hvis i er med af Det fælleskommunale Databehandlersekretariat, DBS, så bør I sætte jer særskilt ind den tekniske understøttelse af samspillet mellem OS2 Kitos og DBS.
### Feltet "Bemærkning"
Her er plads til korte interne noter.
## Fanen "Databehandlingsroller"
Her er der mulighed for at notere roller, f.eks. kan man angive hvem der er Informationssikkerhedsansvarlig.
Du kan tilknytte en rolle og vælge den person i din organisation, der er ansvarlig - på samme måde, som du tilknytter roller i de øvrige moduler i Kitos.
Der er p.t. oprettet en række roller, som kan anvendes. Men kommunerne anvender her en række forskellige betegnelser. Sekretariatet kan derfor oprette flere roller hvis nødvendigt.
Mangler du en rolle, der passer til din kommune, kan du skrive til info@kitos.dk – så får vi den oprettet asap.
## Fanen "Advis"
Her er det muligt at oprette advis. Se separat vejledning om Advis.
## Fanen "Referencer"
Her kan anføres et sagsnummer eller der kan anføres et link.
Klik på "Opret reference"
> **[Billede indsættes her]**



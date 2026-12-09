# Briefing: MijnAgenda-module voor NL-Portal Pink Edition

Voor het team dat de MijnAgenda API als module in [NL-Portal Pink Edition](https://github.com/pinkroccade/nl-portal) implementeert en de vertaling naar de drie afsprakensystemen bouwt. Stand: contract `0.2.0-concept`.

**Wat staat hier niet in:** de vertaling zelf. Dit document geeft het contract, de mapping-aanwijzingen per leverancier, de risico's en de testscenario's.

## 1. Doel en scope

De inwoner ziet in de mijnomgeving:

1. een **lijst** van afspraken,
2. het **detail** van een afspraak,
3. vanuit het detail een **deeplink** om de afspraak te **wijzigen** of te **annuleren** in het afsprakensysteem zelf.

Buiten scope: afspraken aanmaken of wijzigen via deze API, het component voor contactvoorkeuren (levert de gevalideerde e-mailadressen en telefoonnummers), ondernemers en KCC.

## 2. Architectuur

```mermaid
flowchart LR
    FE[Frontend mijnomgeving] --> M[MijnAgenda-module<br/>NL-Portal Pink Edition]
    CV[Contactvoorkeuren-component] -. gevalideerde<br/>identificaties .-> M
    M --> A1[Adapter JCC Afspraken]
    M --> A2[Adapter SmartCJM]
    M --> A3[Adapter Time:Blocker]
    A1 --> S1[(JCC)]
    A2 --> S2[(SmartCJM)]
    A3 --> S3[(Time:Blocker)]
```

- De frontend kent alleen het generieke contract (`mijnagenda-openapi.yaml`). Er mag nergens leveranciersgedrag zichtbaar zijn.
- Per gemeente is één leverancier geconfigureerd. De module kiest de adapter op configuratie, niet op de aanroep.
- Een adapter vertaalt één generieke aanroep naar één of meer leveranciersaanroepen (zie §5).
- **SmartCJM is leidend.** Waar de leveranciers verschillen, ligt het contract dichter bij SmartCJM. De andere adapters passen zich aan.

## 3. Contract in het kort

| Aanroep | Doel |
|---|---|
| `POST /afspraken/opvragen` | Lijst. Zoekt op `email` en/of `telefoonnummer`, filtert op periode en status, pagineert met cursor. |
| `POST /afspraken/{id}/opvragen` | Detail met `wijzigUrl` en `annuleerUrl`. Body bevat de identificaties voor de ownership-controle. |

Belangrijke afspraken:

- **Lijstkaart zonder detailaanroep**: `afspraakIdentificatie`, `onderwerp`, `geplandAanvangsmoment`, `geplandEindmoment`, `status`, `vorm`, `locatieNaam`, `activiteitNamen[]`.
- **`status`** is `gepland`, `geannuleerd`, `afgerond` of `onbekend`. Standaard geen geannuleerde afspraken in de lijst.
- **`vorm`** is `fysiek`, `telefonisch` of `online` (volgt het informatiemodel).
- **Telefoonnummers** zijn E.164 (`+31612345678`). De module normaliseert vóór de aanroep; andere notaties geven `400`.
- **Sortering** vast: `geplandAanvangsmoment` oplopend, daarna `afspraakIdentificatie`.
- **Cursor** is opaque. De adapter mag intern alles ophalen en zelf pagineren.
- **Fouten** zijn `application/problem+json` met een stabiele `code`. `404` bij een afspraak die niet bij de identificaties hoort (niet `403`).

## 4. Verificatiestatus van de leveranciersinformatie

| Leverancier | Bron | Status |
|---|---|---|
| SmartCJM | SmartCX API Documentation v1.14.0 (2026-02-09) | Gelezen. Enkele punten nog te bevestigen, zie §6.2. |
| Time:Blocker | API-documentatie en responsedocument (28-05-2026) | Gelezen. **Geen endpoint gevonden om op e-mail of telefoon te zoeken**, zie §6.3. |
| JCC Afspraken | WARP API v1 en v2 (OpenAPI), JCC-spec "MijnAgenda next", en het issue [open-forms#5347](https://github.com/open-formulieren/open-forms/issues/5347) | Gelezen. Wat een live aanroep nog moet bevestigen (status, deeplinks, tijdzone) staat als **te toetsen** in §6.1. |

Alles hieronder dat niet uit de documentatie volgt, is gemarkeerd als **te toetsen**. Onbekend is niet hetzelfde als niet aanwezig.

## 5. Eén generieke aanroep, meerdere leveranciersaanroepen

| Generiek | Typische vertaling |
|---|---|
| Lijst | 1) afspraken van de klant ophalen (zoeken op identificatie), 2) per afspraak ontbrekende gegevens verrijken (locatienaam, activiteitnamen) uit cache of extra calls. |
| Detail | 1) afspraak ophalen op id, 2) ownership controleren tegen de identificaties, 3) deeplinks bouwen of opvragen. |

Aanbevelingen:

- **Cache stamgegevens** (locaties, activiteiten, services) per tenant met een korte TTL. Dit voorkomt een N+1-patroon bij de lijst.
- **Cache nooit** de deeplinks en geen persoonsgegevens (zie §8).
- Zet **time-outs** per leveranciersaanroep en vertaal ze naar `504`; een onverwacht antwoord wordt `502`; een storing wordt `503`.
- Maak **partial failure** bewust: als verrijking mislukt, geef de lijstkaart met wat bekend is in plaats van de hele lijst te weigeren (velden behalve de verplichte zijn optioneel).

## 6. Mapping en aandachtspunten per leverancier

De velden `x-leveranciersmapping` in de OpenAPI geven per veld een aanzet. Hieronder de belangrijkste punten.

### 6.1 JCC Afspraken (marktleider, moet goed werken)

Bron: JCC-Afspraken WARP API v1 en v2 (OpenAPI, acceptatieomgeving G-Plan) en de door JCC gepubliceerde spec "MijnAgenda next". Gebruik **v2**; de v1-endpoints voor afspraken zijn als deprecated gemarkeerd.

| Generiek | JCC WARP v2 | Opmerking |
|---|---|---|
| Lijst | `POST /api/warp/v2/appointment/list/customer` met `identifications` (`type`: `Email`, `CustomerId` of `SocialSecurityNumber`), `from`, `to` | **Eén identificatie per aanroep.** Meerdere identificaties geven meerdere calls; ontdubbel op `id`. Header `language` is verplicht. |
| Detail | `GET /api/warp/v2/appointment?id={GUID}` | Geen identificatieparameter; ownership controleert de adapter (zie hieronder). |
| `afspraakIdentificatie` | `id` (GUID) | Niet het numerieke `number`; JCC schaft numerieke ID's af. |
| Aanvang, eind | `startDateTime`, `endDateTime` | Controleer offset en tijdzone bij de eerste test. |
| Onderwerp | `activityList[].activity.description` (samengevoegd) | Er is geen apart onderwerp. |
| Activiteiten | `activityList[]`: `amount`, `activity.description`, `activity.necessities` (wat meenemen) | |
| Locatie | `location.id`, `location.description` | Alleen id en omschrijving; adres via `GET /api/warp/v1/location/{id}` (in de v1-spec). |
| Vorm | Niet beschikbaar | Adapter geeft `fysiek` (gedocumenteerde default). |
| Aanmeldkenmerk | QR-tekst via `GET /api/warp/v1/appointment/qrcode?id=` | Alleen nodig voor het detail. |
| Auth | OAuth2 client credentials, scope `warp-api`, tokenendpoint `.../api/warp/v1/connect/token` | `client_secret` moet URL-encoded zijn. |

**Beslissingen voor JCC:**

- **Identificatietypen.** JCC kent `Email` maar **geen telefoonnummer**. De adapter slaat `telefoonnummer` over zolang er een ander ondersteund type is, en geeft anders `400 IDENTIFICATIETYPE_NIET_ONDERSTEUND`. Vraag JCC om `Phone`.
- **Status.** Het afsprakenmodel heeft **geen status**. De adapter leidt `gepland` of `afgerond` af uit de tijd. Geannuleerde afspraken verschijnen vermoedelijk niet in de lijst; `statussen=[geannuleerd]` geeft dan niets terug, zonder fout. **Te toetsen** in de acceptatieomgeving.
- **Ownership bij het detail.** Haal de afspraak op en vergelijk de meegestuurde identificaties met `customerList[]` (`emailAddress`, `phoneNumber`, `mobilePhoneNumber`). Een match met een willekeurige klant in de lijst volstaat; geen match geeft `404`. Telefoonnummers staan in vrij formaat (`06-12345678`); normaliseer naar E.164 met Nederland als standaardland vóór het vergelijken. Vergelijk e-mailadressen niet hoofdlettergevoelig. `isClientVerified` heeft een onbekende betekenis; gebruik het niet zonder navraag.
- **Deeplinks.** Het afsprakenmodel bevat geen link. Wel bestaan `enablesecurelinks` en `idbysecurelink` (secure links), maar de spec beschrijft niet hoe de URL voor de klant wordt opgebouwd. Geef `wijzigUrl` en `annuleerUrl` alleen als `activity.allowInternetAppointmentUpdates` respectievelijk `allowInternetAppointmentCancellations` waar zijn voor alle activiteiten van de afspraak. **Open vraag aan JCC** (R5).
- **Paginering.** Niet ondersteund; haal alles op in de gevraagde periode en pagineer in de adapter. Let op: `from` en `to` zijn verplicht in het verzoekmodel, zet bij ontbreken zinvolle defaults (bijvoorbeeld vandaag tot een jaar vooruit) en leg die vast.
- **Privacy.** `customerList` bevat onder meer geboortedatum, adres en BSN (`socialSecurityNumber`). Geef niets hiervan door in het contract en log het niet.

**JCC-variant "MijnAgenda next".** JCC publiceert zelf een variant van het concept (basis-URL `.../mijnagenda/v1`, scope `warp-api`). Verschillen met dit contract:

| Onderwerp | JCC "MijnAgenda next" | Dit contract (`0.2.0-concept`) |
|---|---|---|
| Soort | `afspraakSoort`: `fysiek` of `online` (telefonisch buiten scope) | `vorm`: ook `telefonisch` |
| Tijden | UTC (`Z`) | ISO 8601 met offset (`Z` is geldig) |
| Detail | `GET /afspraken/{id}` | `POST /afspraken/{id}/opvragen` |
| Identificatie | alleen `email` | `email` en `telefoonnummer` |
| Lijst | zonder status, vorm of paginering | lijstkaart met `status`, `vorm`, paginering |
| Contactinformatie | aanwezig | aanwezig (overgenomen) |
| Deeplinks, status | ontbreken | aanwezig |

Dit contract is leidend. Maak de verschillen bespreekbaar met JCC (zie risico R9).

### 6.2 SmartCJM (leidend)

Bron: SmartCX API v1.14.0.

| Generiek | SmartCJM | Opmerking |
|---|---|---|
| Lijst | `GET {tenant}/api/appointment/list` met `details_key` en `details_value` (bijvoorbeeld `mail`), en `from_appointment_datetime`/`to_appointment_datetime` | **Dit endpoint staat standaard uit en kan alleen server-breed worden ingeschakeld.** Controleer dit per omgeving. |
| Detail | `GET {tenant}/api/appointment/get?uid=` | |
| `afspraakIdentificatie` | `uid` (GUID) | |
| Aanvang | `appointment_datetime` | |
| Eind | `appointment_end_datetime`, anders aanvang + `appointment_duration` (minuten) | `appointment_end_datetime` kan `null` zijn. |
| Activiteiten | `services_json.requested_services.*` (`service_name`, `amount`) | |
| Aanmeldkenmerk | `checkin_code` / `appointment_number` | |
| Ownership | `details_json.mail` vergelijken met de meegestuurde e-mail | Hoofdlettergevoeligheid **te toetsen**. |

Te bevestigen:

- **Zoeken op telefoonnummer.** Het veld in `details_json` waarin het telefoonnummer staat is niet in de documentatie gevonden (alleen `mail`, `first_name`, `last_name`). Welke sleutel gebruikt de wizard? In welke notatie staat het (E.164 of vrije invoer)? De adapter moet normaliseren bij vergelijking.
- **Deeplinks.** `cancel` en `edit` in de API zijn uitvoeringsaanroepen, geen klantlinks. De afspraak heeft een `secret_key`, wat op een publieke beheerpagina wijst. Bevestig bij het productteam wat de URL-opbouw is en hoe lang die geldig is.
- **Statusmapping** (voorstel, te toetsen op `appointment_states`):

| SmartCJM | Generiek |
|---|---|
| `activated`, `requested` | `gepland` |
| `canceled`, `canceled_not_confirmed_intime` | `geannuleerd` |
| `done`, `show_up`, `no_show` | `afgerond` |
| `unknown` | `onbekend` |
| `reserved`, `preserved`, `unpreserved`, `deleted` | niet tonen (reservering of verwijderd, geen afspraak van de klant) |

### 6.3 Time:Blocker

Bron: API-documentatie en responsedocument.

| Generiek | Time:Blocker | Opmerking |
|---|---|---|
| Detail | `GET /v2/bookings/{Guid}` | Dit is het enige leesendpoint voor boekingen in de documentatie. |
| `afspraakIdentificatie` | booking-`Guid` | |
| Aanvang | `TimeStart` | |
| Locatie | `LocationGuid`, naam via `GET /v2/locations` | |
| Activiteiten | `ProductUnits[]` (`ProductGuid`, `Units`), naam via `GET /v2/products` | |
| Status | Boekingstatus: o.a. `Cancelled`, `NoShow`, `CheckedIn`, `Service`, `Ready` | Mapping **te toetsen**: `Cancelled`→`geannuleerd`; `NoShow*`, `Service`, `Ready`, `CheckedIn`→`afgerond`/`gepland` afhankelijk van tijdstip. |
| Auth | Login met API-key en clientsecret (`/v2/userprofiles/login`), daarna bearer token | |

**Grote open vraag: zoeken op klant.** In de documentatie staat geen endpoint om boekingen te vinden op e-mail of telefoonnummer. Er is een call `GET /v2/userprofiles/bybaserole/{domainGuid}/{baseRole}`, maar de functie ervan voor ons doel is niet duidelijk. Boekingen horen bij een dossier en een klant (`CustomerGuid`, `DossierGuid`). Vraag Time:Blocker expliciet:

1. Welke call levert de boekingen van een klant op basis van e-mail of telefoonnummer?
2. Zo nee: is er een webhook of export waarmee we een eigen index kunnen vullen?

Deeplinks: niet gedocumenteerd. Te toetsen.

## 7. Als een leverancier geen zoekfunctie per klant heeft

Het contract blijft hetzelfde. De adapter lost het op. Mogelijke opties, in volgorde van voorkeur:

1. **Leverancier levert de functie.** Vraag een endpoint of filter (beste optie).
2. **Eigen index in de adapter**, gevuld via webhook, export of periodieke synchronisatie. Let op: dit is een tweede bron van persoonsgegevens (AVG: bewaartermijn, verwerkersovereenkomst, minimale velden).
3. **Opzoeken via de klant- of dossier-entiteit** van de leverancier, als die op e-mail of telefoon te vinden is.

Zonder één van deze opties kan de lijst voor die leverancier niet geleverd worden. Maak dat expliciet in het implementatieplan.

## 8. Beveiliging en privacy

- **Deeplinks** (`wijzigUrl`, `annuleerUrl`) kunnen een geheim bevatten. Niet loggen, niet opslaan, niet cachen, alleen gebruiken voor een directe redirect van de ingelogde inwoner. Geef ze bij elke detailaanroep vers uit (de adapter). Houd ze buiten tracing, APM en foutrapportage.
- **Identificaties** (e-mail, telefoon) staan in de request body. Log de body niet. Houd `detail` in foutmeldingen vrij van identificaties.
- **Ownership** bij het detail: de afspraak moet bij één van de meegestuurde identificaties horen, anders `404`. Controleer dit in de adapter, niet in de frontend. Laat niet zien of een id wel bestaat.
- **Gevalideerde gegevens**: de module mag alleen identificaties meesturen die de contactvoorkeuren-component als gevalideerd markeert. De API controleert dat niet (ADR 0001).
- **Markdown** in `aanduidingWatMeeTeNemen` veilig renderen (geen ruwe HTML, geen scripts).
- **`extensies`** niet gebruiken voor functionaliteit.
- **Auth**: OAuth2 client credentials (scope `afspraken:lezen`). De module gebruikt een systeemtoken; er is geen gebruikerscontext.

## 9. Tijd, status en weergave

- Tijdstippen komen met offset. Toon ze in `Europe/Amsterdam`. Let op zomer- en wintertijd en afspraken rond de omschakeling.
- Een **afspraak in het verleden** met status `gepland` hoort de adapter af te leiden naar `afgerond` als de leverancier geen status teruggeeft (te beslissen per leverancier).
- Toon per `vorm` andere gegevens: `fysiek` locatie en adres, `telefonisch` het nummer waarop wordt gebeld (hoeft niet altijd getoond), `online` een link.
- Toon wijzig- en annuleerknoppen alleen als de bijbehorende URL aanwezig is.
- Een link die niet meer werkt (verlopen token) vraagt om het detail opnieuw op te halen, niet om het hergebruiken van een oude link.

## 10. Foutafhandeling

| Situatie | Statuscode |
|---|---|
| Ongeldige body, onbekend type, telefoonnummer niet E.164, `van` > `tot`, ongeldige cursor | `400` `ONGELDIGE_AANVRAAG` |
| Geen enkel meegestuurd identificatietype wordt door de leverancier ondersteund | `400` `IDENTIFICATIETYPE_NIET_ONDERSTEUND` |
| Token ontbreekt of is ongeldig | `401` |
| Scope of client ontbreekt | `403` |
| Afspraak onbekend of niet van de partij | `404` |
| Rate limit | `429` met `Retry-After` |
| Adapterfout | `500` |
| Leverancier gaf onbegrijpelijk antwoord | `502` |
| Leverancier niet bereikbaar | `503` |
| Leverancier te traag | `504` |

Een lege lijst is `200` met een lege array, geen `404`.

## 11. Testscenario's

Dek minimaal dit af per leverancier (en in de mock, zie [`docs/mock-schets.md`](mock-schets.md)):

| # | Scenario |
|---|---|
| T1 | Lijst met afspraken in elke vorm (fysiek, telefonisch, online). |
| T2 | Lege lijst. |
| T3 | Zoeken op e-mail, op telefoonnummer, en op beide (geen dubbele afspraken). |
| T4 | Telefoonnummer niet in E.164 geeft `400`. |
| T5 | Periodegrenzen: afspraak precies op `van` en op `tot` valt erbinnen. |
| T6 | Geannuleerde afspraak: zonder `statussen` niet in de lijst, met `statussen=[geannuleerd]` wel. |
| T7 | Paginering over meerdere pagina's, laatste pagina met `volgende: null`, ongeldige cursor. |
| T8 | Detail van een afspraak van een andere partij geeft `404`. |
| T9 | Detail met en zonder deeplinks; zonder link geen knop. |
| T10 | Leverancier traag, onbereikbaar of onbegrijpelijk (`504`, `503`, `502`). |
| T11 | Afspraak rond zomer- en wintertijd. |
| T12 | Logging bevat geen deeplinks, identificaties of tokens. |
| T13 | Meegestuurde identificaties met hoofdletters in het e-mailadres. |

## 12. Open punten en risico's

| # | Punt | Eigenaar | Impact |
|---|---|---|---|
| R1 | JCC: mapping gebaseerd op de spec, nog niet getoetst tegen live data (status, tijdzone, geannuleerde afspraken). | Adapterbouwers | Hoog (marktleider) |
| R2 | Time:Blocker: geen zoekopdracht per klant bekend. | Navraag leverancier | Hoog |
| R3 | SmartCJM: `appointment/list` staat standaard uit. | Beheer SmartCJM | Middel |
| R4 | SmartCJM: veld voor telefoonnummer en notatie in `details_json`. | Productteam SmartCJM | Middel |
| R5 | Deeplinks per leverancier: opbouw, geldigheid en terugkeer naar de portal. JCC: opbouw secure link onbekend. | Per leverancier | Hoog |
| R6 | Statusmapping per leverancier is een voorstel. | Adapterbouwers | Middel |
| R7 | Het informatiemodel (Respec) mist status, deeplinks en telefoon als identificatie. | Terugkoppeling aan Respec | Laag |
| R8 | Index in de adapter (§7, optie 2) is een extra bron van persoonsgegevens. | Privacy en architectuur | Middel |
| R9 | JCC kent geen telefoonnummer als identificatie en publiceert een afwijkende MijnAgenda-variant. | Afstemming met JCC | Middel |

Zie ook [CHANGELOG](../CHANGELOG.md) voor wat er in deze versie veranderde.

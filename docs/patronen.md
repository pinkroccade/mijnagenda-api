# Gebruikspatronen

Bron: "MijnAfspraken: Algemeen afspraken" (Eerste Concept). De uitgangspunten daarin die de API raken:

- Het afsprakensysteem is de bron; er is geen apart afsprakenregister (Common Ground: eenmalig vastleggen, meervoudig gebruik).
- Een gemeente heeft één afsprakensysteem. Het contract is leverancierneutraal; een adapter in de MijnOmgeving vertaalt naar JCC Afspraken, SmartCJM of Time:Blocker ([ADR 0002](adr/0002-leverancierneutraal-contract.md)).
- Een initiële afspraak maakt de inwoner rechtstreeks in het afsprakensysteem. Dat is geen taak van MijnAfspraken.
- Afspraken worden gevonden op een gevalideerd e-mailadres of telefoonnummer (E.164), zie [ADR 0001](adr/0001-client-credentials-security.md). Het brondocument noemt BSN en KvK-nummer; dat is vervallen.

## Raadplegen

```mermaid
sequenceDiagram
    autonumber
    participant INW as Inwoner
    participant MO as MijnOmgeving
    participant AD as Adapter
    participant AFS as Afsprakensysteem

    INW ->> MO: Raadplegen MijnAfspraken
    MO ->> AD: POST /afspraken/opvragen (identificaties, periode, statussen, cursor)
    AD ->> AFS: één of meer leveranciersaanroepen
    AFS -->> AD: Afspraken
    AD -->> MO: Lijstkaarten + paginering
    MO -->> INW: Tonen afspraken

    INW ->> MO: Raadplegen specifieke afspraak
    MO ->> AD: POST /afspraken/{id}/opvragen (identificaties)
    AD ->> AFS: Afspraak ophalen, ownership controleren, deeplinks bepalen
    AFS -->> AD: Details
    AD -->> MO: Details met wijzigUrl en annuleerUrl
    MO -->> INW: Tonen details
```

POST wordt gebruikt zodat de identificatie niet in een URL of log terechtkomt. De adapter is hier het deel van de MijnOmgeving-keten dat de leverancier kent.

## Wijzigen of annuleren (buiten scope van de API, wel een deeplink)

De MijnOmgeving is vertrek- en eindstation. De inwoner wijzigt of annuleert in het afsprakensysteem zelf, via `wijzigUrl` of `annuleerUrl` uit het detail:

```mermaid
sequenceDiagram
    autonumber
    participant INW as Inwoner
    participant MO as MijnOmgeving
    participant AFS as Afsprakensysteem

    INW ->> MO: Wijzigen of annuleren (afspraak)
    MO ->> INW: Redirect naar wijzigUrl of annuleerUrl
    INW ->> AFS: Wijzigen of annuleren
    AFS -->> INW: Bevestiging
    AFS -->> MO: Redirect terug (door de adapter in de link opgenomen)
    MO -->> INW: Tonen afspraken
```

- De URL is opaque en kan een geheim bevatten: niet loggen, opslaan of cachen; alleen voor een directe redirect.
- Ontbreekt de URL, dan toont de MijnOmgeving geen knop.
- De terugkeer-URL regelt de adapter bij het bouwen van de link. Er is geen parameter hiervoor op deze API.
- Na terugkeer haalt de MijnOmgeving de lijst opnieuw op; de status is dan bijgewerkt.

## Consequenties voor de weergave

- Per vorm toont de MijnOmgeving andere gegevens: online een link, fysiek een locatie, telefonisch het nummer waarop de gemeente belt.
- `aanduidingWatMeeTeNemen` is markdown en moet veilig worden gerenderd.
- Het telefoonnummer van een telefonische afspraak hoeft niet altijd getoond te worden (het model zegt dat expliciet).
- Geannuleerde afspraken staan standaard niet in de lijst; vraag ze met `statussen` op als ze getoond moeten worden.

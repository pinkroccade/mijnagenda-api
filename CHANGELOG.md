# Changelog

Versies volgen semantische versionering. Zolang er geen client is aangesloten geldt `0.x` en zijn breaking changes toegestaan.

## 0.2.0-concept (2026-12-09)

Breaking: er is nog geen consumer, dus geen overgangsperiode.

### Gewijzigd
- `GET /afspraken/{afspraak-identificatie}` is `POST /afspraken/{afspraak-identificatie}/opvragen` met de identificaties in de body (ownership-controle, privacy).
- Het detail geeft `404` (niet `403`) als de afspraak niet bij de identificaties hoort.
- `locatie.type` is vervallen; de vorm staat nu op de afspraak als `vorm`. De waarde `video` is `online` (volgt het informatiemodel). `onbekend` vervalt.
- `geplandAanvangsmoment`, `geplandEindmoment`, `status` en `vorm` zijn verplicht (kardinaliteit 1 in het model).
- `activiteiten` mag leeg zijn (model kent 0..*).

### Toegevoegd
- Identificatietype `telefoonnummer` (E.164 verplicht); `Identificatie` is een `oneOf` met discriminator.
- Lijstkaart met `status`, `vorm`, `locatieNaam` en `activiteitNamen`.
- `statussen`-filter, cursor-paginering (`limiet`, `cursor`, `paginering.volgende`) en vaste sortering.
- Detailvelden `status`, `vorm`, `wijzigUrl`, `annuleerUrl`, `locatie.telefoonnummer` en `extensies`.
- `contactInformatie` in het detail (overgenomen uit het model en de JCC-variant).
- Foutcode `IDENTIFICATIETYPE_NIET_ONDERSTEUND` (`400`) en regels voor adapters die niet alle identificatietypen of statussen kunnen leveren.
- Foutcodes `502` en `504`; `API-Version`-header op `200`-responses.
- `x-leveranciersmapping` per veld (informatief).
- Briefing voor NL-Portal Pink Edition, ADR 0002 en een mockschets.

### Open
- JCC: mapping gebaseerd op WARP v2; status, geannuleerde afspraken, tijdzone en de opbouw van deeplinks nog te toetsen tegen een live omgeving.
- JCC ondersteunt geen telefoonnummer als identificatie.
- Time:Blocker: geen zoekopdracht per klant bekend.

## 0.1.0-concept (2026-04-13)
Eerste conceptspec: zoeken op e-mailadres en detail opvragen.

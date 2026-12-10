# Conformiteit met het informatiemodel

Toets van `mijnagenda-openapi.yaml` (`0.2.0-concept`) tegen het [informatiemodel MijnAgenda](https://vng-realisatie.github.io/MijnAgenda-Respec/)
(bron: `SIM-MijnAgenda.respec.html`). Stand 2026-12-09. Bij elke wijziging van model of spec opnieuw uitvoeren.

Legenda: ✅ gedekt, ⚠️ afwijkend, ❌ ontbreekt.

| Model | Kard. | Spec | |
|---|---|---|---|
| AGENDA-AFSPRAAK.Identificatie | 1 | `afspraakIdentificatie` (verplicht) | ✅ |
| AGENDA-AFSPRAAK.Onderwerp | 0..1 | `onderwerp` | ✅ |
| AGENDA-AFSPRAAK.Gepland aanvangsmoment | 1 | `geplandAanvangsmoment`, verplicht | ✅ |
| AGENDA-AFSPRAAK.Gepland eindmoment | 1 | `geplandEindmoment`, verplicht (adapter berekent bij alleen duur) | ✅ |
| AGENDA-AFSPRAAK.Referentie | 0..1 | ontbreekt | ❌ |
| AGENDA-AFSPRAAK.Aanmeldkenmerk alfanumeriek, mobiel, QR-code | 0..1 | alle drie aanwezig | ✅ |
| Subtypen ONLINE, FYSIEKE, TELEFONISCHE AGENDA-AFSPRAAK | n.v.t. | `vorm` (`fysiek`, `telefonisch`, `online`) plus `locatie` | ✅ (één schema in plaats van subtypen) |
| ONLINE AGENDA-AFSPRAAK.Online adres | 1 | `locatie.onlineAdres`, niet verplicht | ⚠️ niet afdwingbaar per vorm in OAS 3.0 |
| TELEFONISCHE AGENDA-AFSPRAAK.Telefoonnummer agenda-afspraak | 0..1 | `locatie.telefoonnummer` (E.164) | ✅ |
| FYSIEKE AGENDA-AFSPRAAK vindt plaats op LOCATIE | 0..1 | `locatie` | ✅ |
| LOCATIE.Naam | 1 | `locatie.naam`, niet verplicht | ⚠️ |
| LOCATIE.Adres | 0..1 | `locatie.bezoekadres` | ✅ (andere naam) |
| Adres gestructureerd niet conform BAG: regel 1 tot 3 | 0..1 | aanwezig | ✅ |
| Adres.Land | 0..1, referentielijst Land (BRP) | vrije tekst | ⚠️ |
| CONTACTINFORMATIE (naam 1, e-mailadres, telefoonnummer, adres) | 0..1 per afspraak | `contactInformatie` in het detail (optioneel) | ✅ |
| ACTOR (naam) | 0..1 per afspraak | ontbreekt | ❌ |
| ACTIVITEITSOORT (naam 1, aanduiding wat mee te nemen 0..1, markdown) | 0..* | `activiteiten[]`, mag leeg | ✅ |
| ACTIVITEITSOORT OP AGENDA-AFSPRAAK.Aantal | 1 | `aantal` | ✅ |
| PARTIJ.Geverifieerd e-mailadres | 1 | `identificaties[type=email]`, niet gecontroleerd | ⚠️ zie [ADR 0001](adr/0001-client-credentials-security.md) |

## Buiten het model, wel in de spec

- Zoekverzoek met periodefilter (`van`, `tot`), `statussen`-filter en identificaties.
- Identificatietype `telefoonnummer` (E.164). Het model kent alleen een geverifieerd e-mailadres als identificatie van de partij.
- `status` van de afspraak (`gepland`, `geannuleerd`, `afgerond`, `onbekend`).
- `wijzigUrl` en `annuleerUrl` (deeplinks naar het afsprakensysteem).
- Lijstkaart-velden `locatieNaam` en `activiteitNamen`.
- Cursor-paginering en vaste sortering.
- `extensies` voor diagnose.
- Foutstructuur (RFC 7807), rate limiting (`429`) en leveranciersfouten (`502`, `504`).

## Voorgestelde terugkoppeling aan Respec

1. **Status** van een agenda-afspraak ontbreekt (gepland, geannuleerd, afgerond).
2. **Deeplink** voor wijzigen en annuleren (en het terugkeermechanisme) ontbreekt.
3. **Telefoonnummer als identificatie** van de partij: het model gaat uit van een geverifieerd e-mailadres.
4. **Referentie** is in het model aanwezig maar nog niet in de spec; bepaal of het nodig is.
5. JCC publiceert een eigen variant met `afspraakSoort` (alleen fysiek en online) en UTC-tijden; stem de gewenste vorm af.
6. Vorm als subtype versus attribuut: in de API is dat één `vorm`; overweeg dat in het model te harmoniseren.

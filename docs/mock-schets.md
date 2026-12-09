# Schets: mockservice op basis van de MijnAgenda API

Status: schets. Er is geen code. Doel: NL-Portal en de adapters kunnen bouwen en testen zonder een echt afsprakensysteem, en de spec en mock blijven gelijk (kwaliteitseis K12).

## Uitgangspunten

- De mock volgt `mijnagenda-openapi.yaml` en is daaruit zoveel mogelijk **gegenereerd of gevalideerd**. De spec is de bron.
- Eén mock voor het generieke contract. Leveranciersgedrag zit in de adapters, niet in de mock.
- Alleen fictieve data (`example.nl`, geen echte persoonsgegevens).
- Draait lokaal en in CI (container) en is niet bedoeld voor productie.

## Voorgestelde techniek

| Onderdeel | Keuze | Reden |
|---|---|---|
| Basis | [Prism](https://stoplight.io/open-source/prism) (`prism mock`) op de OpenAPI voor de standaardvoorbeelden | Geen eigen code voor happy paths; volgt de spec. |
| Scenariologica | Dunne laag (Node of Kotlin) voor dynamisch gedrag: filteren, paginering, ownership, scenarioselectie | Prism kan geen filter op body of cursor. |
| Auth | Bestaande map `mock/keycloak/` (staat al in `.gitignore`) als OAuth2-server met client credentials en scope `afspraken:lezen` | Past bij ADR 0001. |
| Contracttest | `schemathesis` of `dredd` tegen de mock | Bewijst dat de mock bij de spec past. |
| Verpakking | Eén `docker compose` met mock en Keycloak | Eenvoudig voor NL-Portal-developers. |

## Dataset

Vaste, kleine dataset (JSON-bestand) met fictieve partijen. Elke partij bevat de combinaties die de testscenario's nodig hebben (zie [briefing §11](briefing-nl-portal-pink-edition.md)):

| Partij (fictief) | Identificaties | Afspraken |
|---|---|---|
| P1 | `p1@example.nl` | 3 afspraken: fysiek, telefonisch, online, alle `gepland` |
| P2 | `p2@example.nl`, `+31600000002` | Zelfde afspraak via beide identificaties (test op dubbelen) |
| P3 | `p3@example.nl` | Geen afspraken (lege lijst) |
| P4 | `p4@example.nl` | 60 afspraken (paginering), waarvan enkele `geannuleerd` en `afgerond` |
| P5 | `p5@example.nl` | Afspraken precies op `van`- en `tot`-grens, en rond omschakeling zomertijd |
| P6 | `p6@example.nl` | Afspraak zonder `wijzigUrl` en `annuleerUrl` |

## Gedrag

| Aanroep | Gedrag |
|---|---|
| `POST /afspraken/opvragen` | Filtert op identificaties (e-mail case-insensitief, telefoon exact E.164), periode (inclusief), `statussen` (default zonder geannuleerd), sorteert op aanvang en id, pagineert met opaque cursor. Valideert E.164 en `van <= tot`. |
| `POST /afspraken/{id}/opvragen` | Geeft het detail als de afspraak bij een meegestuurde identificatie hoort; anders `404 AFSPRAAK_NIET_GEVONDEN`. Deeplinks krijgen elke aanroep een nieuw token (`?t=...`). |

## Foutscenario's

Selecteerbaar via een testheader (alleen in de mock, niet in de spec), bijvoorbeeld `X-Mock-Scenario`:

| Waarde | Effect |
|---|---|
| `leverancier-timeout` | `504 TIMEOUT_LEVERANCIER` na vertraging |
| `leverancier-down` | `503 SERVICE_NIET_BESCHIKBAAR` |
| `leverancier-onzin` | `502 ONGELDIG_ANTWOORD_LEVERANCIER` |
| `rate-limit` | `429` met `Retry-After` |
| `geen-token` | `401` zonder geldig token (volgt ook uit Keycloak) |

## Wat de mock niet doet

- Geen leveranciersspecifieke API's of data (SmartCJM-GUID's, JCC-WARP, Time:Blocker-dossiers).
- Geen echte tokens in deeplinks; de URL is alleen een voorbeeld.
- Geen validatie van de eigenaar van de identificatie (net als de echte API).

## Volgende stappen

1. Prism op de huidige spec starten en de voorbeelden controleren.
2. Dataset en scenarioselectie bouwen.
3. Keycloak-realm met client en scope toevoegen.
4. Contracttest in CI (workflow naast `oas3-validatie`).
5. Mock uitbreiden als de JCC-spec leidt tot wijzigingen in het contract.

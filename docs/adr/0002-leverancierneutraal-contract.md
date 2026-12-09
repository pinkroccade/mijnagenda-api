# 0002: Leverancierneutraal contract met adapter per afsprakensysteem

## Status
Voorgesteld (opdrachtgever heeft de uitgangspunten bevestigd in de ontwerpsessie van 2026-12-09). Wordt Geaccepteerd na review.

## Context
De mijnomgeving (NL-Portal Pink Edition) moet afspraken tonen uit drie afsprakensystemen met elk een eigen API: JCC Afspraken, SmartCJM en Time:Blocker. De frontend mag niets van de leverancier merken. De vertaling naar de leverancier wordt gebouwd in de backend-module van NL-Portal, niet in deze repo.

## Beslissing
- Deze API is het **canonieke, leverancierneutrale contract**. Een adapter per leverancier vertaalt één generieke aanroep naar één of meer leveranciersaanroepen.
- **SmartCJM is leidend** voor het contract; de andere adapters passen zich aan.
- Het contract bevat geen leveranciersbegrippen (geen GUID-structuur, `secret_key`, wizard-uid of dossier). Leverancierspecifiek is alleen toegestaan in `extensies` (diagnose, nooit voor functionaliteit).
- **Lijst en detail**: de lijst bevat een volledige kaart zonder detailaanroep; het detail (`POST`, met identificaties in de body) bevat de deeplinks.
- **Status** (`gepland`, `geannuleerd`, `afgerond`, `onbekend`) en **vorm** (`fysiek`, `telefonisch`, `online`) zijn gesloten verzamelingen. Wat niet past mapt de adapter naar `onbekend` (status) of een gedocumenteerde default (vorm).
- **Wijzigen en annuleren** gebeurt in het afsprakensysteem. De API levert alleen opaque `wijzigUrl` en `annuleerUrl`; wie ze bouwt is de adapter of de leverancier, niet de consumer.
- **Ownership**: de afspraak moet bij minimaal één meegestuurde identificatie horen, anders `404` (niet `403`).
- **Paginering** is cursor-gebaseerd; de adapter mag intern alles ophalen en zelf snijden.
- **Identificatietypen**: `email` en `telefoonnummer` (E.164).
- Een adapter hoeft niet alle identificatietypen of statussen te ondersteunen. Een niet ondersteund identificatietype wordt overgeslagen zolang er een ander ondersteund type is; anders `400 IDENTIFICATIETYPE_NIET_ONDERSTEUND`. Een status die het systeem niet kent komt niet voor, zonder fout.
- Dit contract is leidend boven de variant "MijnAgenda next" die JCC publiceert; verschillen staan in de briefing.
- `x-leveranciersmapping` in de spec is informatief voor adapterbouwers en geen onderdeel van het contract.

## Consequenties
- Het contract past bij de zwakste leverancier alleen waar dat onvermijdelijk is. Wat een leverancier niet kan (bijvoorbeeld zoeken per klant), lost de adapter op of is een aansluitvoorwaarde. Zie de briefing.
- De adapter kan een tweede bron van persoonsgegevens worden als een eigen index nodig is; dat vraagt een privacybeoordeling.
- Deeplinks bevatten mogelijk geheimen; de consumer mag ze niet loggen of cachen.
- Het informatiemodel (Respec) mist status, deeplinks en telefoonnummer als identificatie. Terugkoppeling volgt, zie [conformiteit](../informatiemodel-conformiteit.md).
- Het contract is een breaking change ten opzichte van `0.1.0-concept` (detail via `POST`); zie [CHANGELOG](../../CHANGELOG.md).

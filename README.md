# source-nl-wettelijke-rente

Een historische test-Source voor [Checkable Law](https://github.com/checkablelaw): de tekst van artikel 1 van het Besluit vaststelling wettelijke rente (BWBR0047640), zoals die gold van **1 januari 2025 tot en met 17 december 2026**.

- Gemaakt met de [Checkable Law source template](https://github.com/checkablelaw/source-template)
- Te testen en te bouwen met de [Checkable Law CLI](https://github.com/checkablelaw/cli), `check`
- [Resultaten van de officiële controle](https://github.com/mischasigtermans/source-nl-wettelijke-rente/actions/workflows/source-check.yml) op GitHub

Dit is geen bron voor de actuele rente. Voor elke dag buiten die periode geeft de Source geen tekst, maar `outside_coverage`. Niemand heeft de antwoorden onafhankelijk beoordeeld.

Het gaat om de wettelijke rente van artikel 6:119 BW. De rente voor handelstransacties (artikel 6:119a BW) hoort er niet bij.

## Antwoorden

| Dag | Artikel 1 |
| --- | --- |
| 31 december 2024 | `outside_coverage` |
| 1 januari 2025 | "zes procent per jaar", editie 2025-01-01_0 |
| 31 december 2025 | "zes procent per jaar", editie 2025-01-01_0 |
| 1 januari 2026 | "vier procent per jaar", editie 2026-01-01_0 |
| 17 december 2026 | "vier procent per jaar", editie 2026-01-01_0 |
| 18 december 2026 | `outside_coverage` |
| 1 januari 2027 | `outside_coverage` |

`tests/cases.toml` legt deze antwoorden vast. De bouw weigert als er een afwijkt.

## Testen en bouwen

Installeer eerst [de CLI](https://github.com/checkablelaw/cli), versie 0.2.0 of nieuwer. Versie 0.1.0 kent `check source` nog niet. Voer daarna in deze map uit:

```sh
check source install --from <releasemap>
check source test
check source build
```

`<releasemap>` is de uitgepakte map van een release van de core. Voor de huidige `Source.lock` is dat `source-core-0.19.0.tar.gz` van [release v0.19.0](https://github.com/checkablelaw/source-template/releases/tag/v0.19.0). Die lock noemt alleen programma's voor Linux, dus op een Mac stopt `install`. `install` neemt uit de map precies de versie die in `Source.lock` staat en controleert de controlesom. Daarna werken `test` en `build` zonder die map en zonder netwerk. `build` zet het pakket in `package/`, en die map moet leeg zijn of nog niet bestaan. Het pakket heet `wettelijke-rente`, met jurisdictie `nl`.

## De core bijwerken

```sh
check source update --from <nieuwe releasemap>
git diff Source.lock
check source test
```

`update` test de Source eerst met de nieuwe core en toont wat er in het pakket verandert. Daarna past het alleen `Source.lock` aan, niet de bronbestanden, de dekking of de pakketversie.

Een nieuwe core kan ook een aanpassing in `Source.toml` of `tests/cases.toml` vragen. `update` weigert dan en laat `Source.lock` staan. Bouw eerst het oude pakket, pas de bestanden aan en voer `update` opnieuw uit. `update` kan in dat geval geen verschil tonen, dus vergelijk de twee pakketten zelf. Verandert de inhoud van het pakket, geef het dan in `Source.toml` een nieuwe versie.

Leg `Source.lock` en alles wat je voor de nieuwe core aanpast samen in één commit vast.

### Terug naar de vorige core

Is de update al vastgelegd, draai dan die commit terug:

```sh
git revert <commit>
```

Is de update nog niet vastgelegd, zet de wijzigingen dan opzij. Noem elk bestand dat je voor de nieuwe core aanpaste. Paste je niets aan, dan is `Source.lock` genoeg:

```sh
git stash push -u Source.lock Source.toml tests/cases.toml
```

Installeer en test daarna de vorige core. Dat werkt ook zonder netwerk, zolang die core nog in de cache staat:

```sh
check source install
check source test
```

## Welk bestand doet wat

| Bestand | Inhoud |
| --- | --- |
| `Source.toml` | Pakket, jurisdictie, rechten, edities en dekking, en hoe de core de XML van het Basiswettenbestand leest |
| `inputs/` | De ongewijzigde bestanden van de overheid, met [herkomst](inputs/PROVENANCE.md) en controlesommen |
| `tests/cases.toml` | De verwachte antwoorden, ook buiten de dekking |
| `Source.lock` | De vastgelegde versie van de core. Wijzig dit bestand alleen met `check source update` |

## Waarom de dekking op 17 december 2026 stopt

Op die dag maakte de uitgever de editielijst in deze repository. Stb. 2026, 447, uitgegeven op 10 december 2026, wijzigt "vier procent" in "vijf procent" per 1 januari 2027. De lijst bevat die editie nog niet, en geeft de editie 2026 de einddatum `9999-12-31`.

Die datum bewijst niet dat "vier procent" ook na de lijst geldt. De core weigert daarom een dekking na 17 december 2026. Een nieuwere lijst met de editie 2027 is nodig om verder te gaan.

## Voor wie dit beoordeelt

- Het bestand noemt zijn dag, maar niet het label van de uitgever. Alleen de editielijst, met een SHA-512 per bestand, koppelt een tekst aan zijn editie.
- Beide lezingen halen het artikelnummer uit hetzelfde element, `nr`. Een fout van de uitgever in dat nummer valt dus niet op.
- De lezer vindt ook artikel 2 en 3 van het besluit. Daar zijn geen testgevallen voor.
- De Staatsbladen zijn bewijsstukken. De controle vergelijkt alleen hun digest en leest hun tekst niet.

## Licentie

De configuratie valt onder de [Apache License 2.0](LICENSE) en de documentatie onder [CC BY 4.0](LICENSE-docs.txt). De bestanden van de overheid houden hun eigen voorwaarden. [NOTICE](NOTICE) zegt wat waaronder valt.

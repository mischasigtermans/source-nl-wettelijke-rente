# source-nl-wettelijke-rente

Een historische Source voor [Checkable Law](https://github.com/checkablelaw): de tekst van artikel 1 van het Besluit vaststelling wettelijke rente (BWBR0047640), zoals die gold van **1 januari 2023 tot en met 17 december 2026**.

Dit is geen bron voor de actuele rente. Voor elke dag buiten die periode geeft de Source geen tekst, maar `outside_coverage`. Niemand heeft de antwoorden onafhankelijk beoordeeld.

Het gaat om de wettelijke rente van artikel 6:119 BW. De rente voor handelstransacties (artikel 6:119a BW) hoort er niet bij.

## Antwoorden

| Dag | Artikel 1 |
| --- | --- |
| 1 januari tot en met 30 juni 2023 | "vier procent per jaar", editie 2023-01-01_0 |
| 1 juli tot en met 31 december 2023 | "zes procent per jaar", editie 2023-07-01_0 |
| 1 januari tot en met 31 december 2024 | "zeven procent per jaar", editie 2024-01-01_0 |
| 1 januari tot en met 31 december 2025 | "zes procent per jaar", editie 2025-01-01_0 |
| 1 januari tot en met 17 december 2026 | "vier procent per jaar", editie 2026-01-01_0 |
| Elke andere dag | `outside_coverage` |

[`datasets/wettelijke-rente/tests/cases.toml`](datasets/wettelijke-rente/tests/cases.toml) legt de antwoorden op de grensdagen vast. De bouw weigert als er een afwijkt.

De dekking stopt op de dag waarop de uitgever zijn editielijst maakte. Stb. 2026, 447 maakt er per 1 januari 2027 "vijf procent" van, maar die editie staat nog niet in de lijst. [De herkomst](datasets/wettelijke-rente/PROVENANCE.md) zegt meer over de bestanden, de dekking en de rechten.

## Testen en bouwen

[De handleiding van `check source`](https://github.com/checkablelaw/cli/blob/main/docs/source.md) legt uit hoe je een Source test en bouwt, en hoe je de core bijwerkt of terugzet. [`Source.lock`](Source.lock) noemt de core die je nodig hebt.

GitHub draait bij elke push [de officiële controle](https://github.com/mischasigtermans/source-nl-wettelijke-rente/actions/workflows/source-check.yml).

## Voor wie dit beoordeelt

- Het bestand noemt zijn dag, maar niet het label van de uitgever. Alleen de editielijst, met een SHA-512 per bestand, koppelt een tekst aan zijn editie.
- Beide lezingen halen het artikelnummer uit hetzelfde element, `nr`. Een fout van de uitgever in dat nummer valt dus niet op.
- De lezer vindt ook artikel 2 en 3 van het besluit. Daar zijn geen testgevallen voor.
- De Staatsbladen zijn bewijsstukken. De controle vergelijkt alleen hun digest en leest hun tekst niet.

## Licentie

De configuratie valt onder de [Apache License 2.0](LICENSE) en de documentatie onder [CC BY 4.0](LICENSE-docs.txt). De bestanden van de overheid houden hun eigen voorwaarden. [NOTICE](NOTICE) zegt wat waaronder valt.

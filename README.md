# source-nl-wettelijke-rente

Een historische test-Source voor [Checkable Law](https://github.com/checkablelaw): de tekst van artikel 1 van het Besluit vaststelling wettelijke rente (BWBR0047640), zoals die gold van **1 januari 2025 tot en met 17 december 2026**.

Dit is geen bron voor de actuele rente. Voor elke dag buiten die periode geeft de Source geen tekst, maar `outside_coverage`. Niemand heeft deze Source onafhankelijk beoordeeld.

Het gaat om de wettelijke rente van artikel 6:119 BW. De rente voor handelstransacties (artikel 6:119a BW) hoort er niet bij.

## Antwoorden

| Dag | Artikel 1 |
| --- | --- |
| 31 december 2024 | `outside_coverage` |
| 1 januari 2025 | "zes procent per jaar", editie 2025-01-01 |
| 31 december 2025 | "zes procent per jaar", editie 2025-01-01 |
| 1 januari 2026 | "vier procent per jaar", editie 2026-01-01 |
| 17 december 2026 | "vier procent per jaar", editie 2026-01-01 |
| 18 december 2026 | `outside_coverage` |
| 1 januari 2027 | `outside_coverage` |

`cases.json` legt deze antwoorden vast. `build-package` weigert als er een afwijkt.

## Waarom de dekking op 17 december 2026 stopt

Op die dag maakte de uitgever de editielijst in deze repository. Stb. 2026, 447, uitgegeven op 10 december 2026, wijzigt "vier procent" in "vijf procent" per 1 januari 2027. De lijst bevat die editie nog niet, en geeft de editie 2026 de einddatum `9999-12-31`.

Zet `coverage` daarom niet verder dan de lijst. De meegeleverde `core` houdt dat niet zelf tegen en zou dan voor 2027 ten onrechte "vier procent" geven. Alleen de testgevallen vangen dat hier af. [De herkomst](inputs/PROVENANCE.md) zegt meer over de bestanden.

## Zelf draaien

Je hebt Rust 1.88 of later en een C-linker nodig. Na het klonen werkt alles zonder netwerk.

```sh
cargo build --release --locked --offline --manifest-path rust/Cargo.toml
alias core=rust/target/release/checkable-source
core check-inputs
core lookup BWBR0047640 1 2025-12-31
core lookup BWBR0047640 1 2026-01-01
core build-package /tmp/wettelijke-rente
```

Het pakket heet `wettelijke-rente`, met jurisdictie `nl`.

## Voor wie dit beoordeelt

- Beide lezingen halen het artikelnummer uit hetzelfde element, `nr`. Een fout van de uitgever in dat nummer valt dus niet op.
- De lezer vindt ook artikel 2 en 3 van het besluit. Daar zijn geen testgevallen voor.
- De Staatsbladen zijn bewijsstukken. De controle vergelijkt alleen hun digest en leest hun tekst niet.

## Licentie

De code valt onder de [Apache License 2.0](LICENSE) en de documentatie onder [CC BY 4.0](LICENSE-docs.txt). De bestanden van de overheid houden hun eigen voorwaarden. [NOTICE](NOTICE) zegt wat waaronder valt.

Gemaakt met de [Checkable Law source template](https://github.com/checkablelaw/source-template), commit `11c0c8c`. De uitleg over de core staat daar. In `rust/README.md` verwijzen enkele links naar delen van de template die hier niet staan, zoals `python/`.

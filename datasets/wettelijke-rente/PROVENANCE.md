## Wat letterlijk is en wat van de maker is

Dit deel schreef de maker van deze Source. In het pakket zet source-core er een deel boven, uit `Source.toml`, `Dataset.toml` en `retrieval.toml`.

Letterlijke woorden van de overheid staan alleen in de citaatblokken hieronder, zonder de XML-opmaak. Vaste spaties (U+00A0) uit de XML zijn behouden. Al het andere is toelichting van de maker. Die neemt titels, datums en namen van elementen over uit de bestanden.

De twee zinnen over CC-0 die source-core onder "Rights" zet, geven weer wat de maker op 28 december 2026 op data.overheid.nl las. Ze zijn geen citaat. De pagina's zitten niet in dit pakket.

- De pagina over het Basis Wetten Bestand geeft de dataset de licentie CC-0 (1.0). De beschrijving noemt de regelingen in XML en het manifest-bestand per regeling.
- De pagina over de officiële bekendmakingen geeft die dataset ook CC-0 (1.0). De beschrijving noemt het Staatsblad, maar niet de XML daarvan.

## Artikel 1, uit het Basiswettenbestand (BWB)

`BWBR0047640/BWBR0047640_2023-01-01_0.xml`, artikel 1, element `al`:

> De wettelijke rente als bedoeld in artikel 119 van boek 6 van het Burgerlijk Wetboek, wordt vastgesteld op vier procent per jaar.

`BWBR0047640/BWBR0047640_2023-07-01_0.xml`, artikel 1, element `al`:

> De wettelijke rente als bedoeld in artikel 119 van boek 6 van het Burgerlijk Wetboek, wordt vastgesteld op zes procent per jaar.

`BWBR0047640/BWBR0047640_2024-01-01_0.xml`, artikel 1, element `al`:

> De wettelijke rente als bedoeld in artikel 119 van boek 6 van het Burgerlijk Wetboek, wordt vastgesteld op zeven procent per jaar.

`BWBR0047640/BWBR0047640_2025-01-01_0.xml`, artikel 1, element `al`:

> De wettelijke rente als bedoeld in artikel 119 van boek 6 van het Burgerlijk Wetboek, wordt vastgesteld op zes procent per jaar.

`BWBR0047640/BWBR0047640_2026-01-01_0.xml`, artikel 1, element `al`:

> De wettelijke rente als bedoeld in artikel 119 van boek 6 van het Burgerlijk Wetboek, wordt vastgesteld op vier procent per jaar.

## De wijzigingen, uit het Staatsblad

`staatsblad/stb-2025-438.xml`, uitgegeven op 18 december 2025, artikel I en II:

> In artikel 1 van het Besluit van 15 december 2022 tot vaststelling wettelijke rente wordt «zes procent» vervangen door «vier procent».

> Dit besluit treedt in werking met ingang van 1 januari 2026.

`staatsblad/stb-2026-447.xml`, uitgegeven op 10 december 2026, artikel I en II:

> In artikel 1 van het Besluit van 15 december 2022 tot vaststelling wettelijke rente wordt «vier procent» vervangen door «vijf procent».

> Dit besluit treedt in werking met ingang van 1 januari 2027.

De overgang van zes naar vier procent per 2026 staat dus in het BWB en in het Staatsblad. De volledige zin van artikel 1 staat in dit pakket alleen in het BWB.

Voor de eerdere edities noemt het BWB deze Staatsbladen als bron van artikel 1. De zinnen in de tabel zijn geen citaat.

| Staatsblad | Uitgegeven | Artikel 1 wordt | Vanaf |
| --- | --- | --- | --- |
| Stb. 2022, 520 | 19 december 2022 | vier procent | 1 januari 2023 |
| Stb. 2023, 235 | 30 juni 2023 | zes procent, was vier | 1 juli 2023 |
| Stb. 2023, 484 | 22 december 2023 | zeven procent, was zes | 1 januari 2024 |
| Stb. 2024, 395 | 12 december 2024 | zes procent, was zeven | 1 januari 2025 |

Stb. 2022, 520 is volgens het BWB ook de bron van artikel 2 en 3.

### Hoe de maker deze vier Staatsbladen las

In versie 0.3.0 stond hier dat de maker de pagina's van alle vier had gelezen. Dat klopte niet voor Stb. 2022, 520. Voor die versie las hij op 28 december 2026:

- Stb. 2022, 520: alleen besluittekst in een zoekresultaat. De pagina zelf opende hij niet.
- Stb. 2023, 235: de volledige pagina.
- Stb. 2023, 484 en Stb. 2024, 395: fragmenten van de pagina, met daarin de wijziging en de ingangsdatum.

Na het uitbrengen van 0.3.0 controleerde de maker alle vier opnieuw, op 28 december 2026 om 20:28 uur UTC. Hij haalde deze XML-bestanden rechtstreeks op:

| Staatsblad | Adres | SHA-256 |
| --- | --- | --- |
| Stb. 2022, 520 | https://repository.overheid.nl/frbr/officielepublicaties/stb/2022/stb-2022-520/1/xml/stb-2022-520.xml | `23adad914a36d6161cdceb96035a252cb2bbc9eac55e7576f7389d437542d3c5` |
| Stb. 2023, 235 | https://repository.overheid.nl/frbr/officielepublicaties/stb/2023/stb-2023-235/1/xml/stb-2023-235.xml | `0f8e22df1d09045aa2174be51da8218359e6adb0fbd0c9bd719478823a7f75f2` |
| Stb. 2023, 484 | https://repository.overheid.nl/frbr/officielepublicaties/stb/2023/stb-2023-484/1/xml/stb-2023-484.xml | `11c66d03c812c566ed00bced5f1060bdb13faac1710291e01c4b25d7d9a53ce3` |
| Stb. 2024, 395 | https://repository.overheid.nl/frbr/officielepublicaties/stb/2024/stb-2024-395/1/xml/stb-2024-395.xml | `01a5621575986890cb8c7d0b34d33893fefcb54696ce35e7e357371e267ef8d5` |

Hij las ook de volledige pagina's op zoek.officielebekendmakingen.nl, via een dienst die een pagina als tekst teruggeeft. In de XML en op de pagina's staan het nieuwe percentage, de ingangsdatum en de dag van uitgifte uit de tabel. In de drie wijzigingsbesluiten staat ook het oude percentage. Nieuw percentage en ingangsdatum zijn gelijk aan die in de BWB-editie van dezelfde dag.

De controle ging over artikel 1 en de ingangsdatum, niet over artikel 2 en 3. De pdf's las de maker niet. De bestanden en pagina's van deze vier Staatsbladen zitten niet in dit pakket.

### De Staatsbladen in dit pakket

Dat `staatsblad/stb-2026-447.xml` nummer 447 van het Staatsblad van 2026 is, volgt uit het downloadadres en uit een verwijzing van de uitgever in het bestand. Die verwijzing, `OVERHEIDop.externMetadataRecord`, bevat `stb-2026-447` in haar adres. Een apart veld met jaargang en nummer zit niet in dit pakket.

De lezer gebruikt de Staatsbladen niet voor antwoorden. Source-core controleert alleen hun grootte en SHA-256.

## Uit welke elementen de woorden komen

De lezer zoekt elk `artikel` binnen `wettekst` en geeft daarvan `kop` tot en met `al` terug. Dit zijn de plaatsen in bytes:

| Editie | Artikel 1 | Artikel 2 | Artikel 3 |
| --- | --- | --- | --- |
| 2023-01-01_0 | 5306 tot 5646 | 7108 tot 7364 | 8826 tot 8974 |
| 2023-07-01_0 | 5300 tot 5639 | 7089 tot 7345 | 8807 tot 8955 |
| 2024-01-01_0 | 5300 tot 5641 | 7091 tot 7347 | 8809 tot 8957 |
| 2025-01-01_0 | 5300 tot 5639 | 7089 tot 7345 | 8807 tot 8955 |
| 2026-01-01_0 | 5300 tot 5640 | 7090 tot 7346 | 8808 tot 8956 |

- De woorden van een artikel staan in `kop/label`, `kop/nr` en `al`, met de tekst van een `extref` binnen `al`.
- Na `al` volgt in elk artikel een element `meta-data`, met gegevens van de uitgever over bron, datums en verwijzingen. Het staat ongewijzigd in het bestand, maar valt buiten de plaatsen hierboven.
- De opmaak binnen `kop` en `al` komt wel mee. Attributen, zoals de verwijzing in een `extref`, zijn geen woorden van het artikel.

Een programma las in alle vijf edities alle elementen binnen `wettekst`. Buiten `meta-data` vond het alleen de elementen hierboven. Het vond geen noten, redactionele elementen, HTML, als tekst geschreven opmaak, CDATA of XML-commentaar.

De titel "Besluit vaststelling wettelijke rente" in `Dataset.toml` komt uit `citeertitel`. De uitgever markeert die als `redactioneel`. Het opschrift van het besluit is:

> Besluit van 15 december 2022 tot vaststelling wettelijke rente

## Juridische status

Over het Staatsblad zegt de uitgever op https://zoek.officielebekendmakingen.nl/stb-2025-438.html en https://zoek.officielebekendmakingen.nl/stb-2026-447.html, opgehaald op 26 december 2026:

> De hier aangeboden pdf-bestanden van het Staatsblad, Staatscourant, Tractatenblad, provinciaal blad, gemeenteblad, waterschapsblad en blad gemeenschappelijke regeling vormen de formele bekendmakingen in de zin van de Bekendmakingswet en de Rijkswet goedkeuring en bekendmaking verdragen voor zover ze na 1 juli 2009 zijn uitgegeven.

Dit pakket bevat de XML van die twee Staatsbladen, niet de pdf's of de pagina's.

De vijf editiebestanden van het BWB zijn geconsolideerde tekst. Daarom staat bij elke editie in `Dataset.toml` `publication_status = "consolidation"`. De bestanden noemen dat woord zelf niet. De maker leidt het af uit deze gegevens:

- https://standaarden.overheid.nl/bwb omschrijft een toestand als de tekst van de geconsolideerde regelgeving, met het schema `toestand_2016-1.xsd`. De uitgever stelt de inhoud van het BWB redactioneel samen.
- Alle vijf hebben `toestand` als buitenste element. Dat noemt hetzelfde schema, het nummer BWBR0047640 en de ingangsdatum van de editie.
- `manifest.xml` van de uitgever koppelt elk bestand met een SHA-512 aan zijn editie.

De tekst uit het BWB is geen officiële bekendmaking. Dat zegt de uitgever op https://overheid.nl/help/wet-en-regelgeving/inhoud-actualiteit-volledigheid-en-betrouwbaarheid.

De maker las beide pagina's op 28 december 2026. De zinnen hierboven zijn geen citaat en de pagina's zitten niet in dit pakket.

## Herkomst en voorwaarden voor hergebruik

De bestanden van de overheid in dit pakket komen uit het Basis Wetten Bestand en de officiële bekendmakingen. Data.overheid.nl noemt Logius als eigenaar van beide datasets.

Logius stelt voorwaarden aan hergebruik van persoonsgegevens in zijn documenten: https://standaarden.overheid.nl/hergebruik/wettelijk-kader. Wie dit pakket ontvangt, krijgt deze bestanden onder dezelfde voorwaarden. Vermeld bij doorgeven de herkomst en deze voorwaarden.

De maker las de pagina op 28 december 2026. Ze zit niet in dit pakket.

## Dekking tot en met 17 december 2026

Het BWB geeft de editie 2026 de einddatum `9999-12-31`. Stb. 2026, 447 wijzigt artikel 1 per 1 januari 2027, maar de lijst van 17 december bevat die editie nog niet. De dekking stopt daarom op de dag waarop de lijst is gemaakt.

De editie 2027 komt erbij zodra het BWB haar publiceert. Ze wordt niet uit het wijzigingsbesluit samengesteld.

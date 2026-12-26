# OpenWoord

*Een parafrase van de Statenvertaling*

**OpenWoord** geeft de hele Bijbel weer in begrijpelijke, hedendaagse taal:
het Oude en Nieuwe Testament en de apocriefe boeken. Het hoort bij de
[OpenVertaling](https://github.com/code4missions/open-vertaling) en volgt dezelfde
versindeling, zodat de twee teksten vers voor vers naast elkaar gelegd kunnen worden. Lezen,
zoeken en luisteren kan op [openvertaling.nl](https://openvertaling.nl).

Deze repository bevat de actuele tekst van OpenWoord als JSON, en alleen die. De
OpenVertaling zelf, met kanttekeningen, verwijzingen en grondtekst, staat in
[open-vertaling](https://github.com/code4missions/open-vertaling).

## Licentie

De tekst van OpenWoord is **publiek domein**. Je mag hem kopiëren, bewerken,
drukken en verspreiden, ook commercieel, zonder toestemming te vragen. Een bronvermelding
("OpenWoord, openvertaling.nl") stellen wij op prijs, maar is niet verplicht.

## Wat staat waar

```
versie.json             het versienummer van deze export, met aantallen
boeken.json             de 82 boeken in volgorde, met aantal hoofdstukken en verzen
boeken/<slug>.json      één bestand per boek
usfm/<nr>-<CODE>.usfm   de tekst als USFM, één bestand per boek
usx/<CODE>.usx          de tekst als USX, één bestand per boek
osis/<nr>-<Code>.xml    de tekst als OSIS, één bestand per boek
osis/nldow.conf         voorstel voor het .conf-bestand van een SWORD-module
```

De `slug` is de naam van het boek in kleine letters zonder spaties: `genesis`, `1samuel`,
`johannes`, `openbaring`. `boeken.json` geeft ze allemaal. `testament` is `OT`, `NT` of `AP`
(de apocriefe boeken). Slugs, hoofdstukken en versnummers zijn gelijk aan die van de
OpenVertaling.

In `versie.json` staan `version` (het versienummer) en de aantallen boeken,
hoofdstukken en verzen. Wie de tekst overneemt, kan aan `version` zien of er iets nieuws is.

### Een boek: `boeken/<slug>.json`

```json
{
    "book": { "slug": "johannes", "name": "Johannes", "testament": "NT", "order": 59 },
    "chapters": [
        {
            "chapter": 3,
            "title": "Nieuw leven van God",
            "headings": [
                { "verse": 1, "title": "Opnieuw geboren worden" },
                { "verse": 16, "title": "God geeft Zijn Zoon" }
            ],
            "verses": [
                {
                    "verse": 16,
                    "text": "Want God had de wereld zo lief dat Hij Zijn enige Zoon gaf. …",
                    "html": "<span class=\"god-speaks\"><i>Want God had de wereld zo lief dat Hij Zijn enige Zoon gaf. …</i></span>"
                }
            ]
        }
    ]
}
```

| Veld | Betekenis |
|---|---|
| `title` | De titel van het hoofdstuk (kan `null` zijn). |
| `headings` | De kopjes boven de tekstgedeelten; `verse` is het vers waar het kopje vóór staat. OpenWoord heeft eigen kopjes, anders dan de OpenVertaling. |
| `text` | De verstekst als platte tekst. |
| `html` | Dezelfde tekst met opmaak: `<span class="god-speaks">`, `<span class="direct-speech">` en verwante klassen (wie er spreekt), en `<i>`, `<em>`, `<b>`, `<strong>`, `<br>`. |

Wie alleen de tekst nodig heeft, gebruikt `text`.

### USFM, USX en OSIS: `usfm/`, `usx/` en `osis/`

Voor bijbelprogramma's staat de tekst ook in de formaten waarin die een vertaling
inlezen: [USFM](https://ubsicap.github.io/usfm/) 3.0 (Paratext, eBible.org),
[USX](https://ubsicap.github.io/usx/) 3.0 (de XML-vorm van USFM: Paratext, Digital Bible
Library) en [OSIS](https://wiki.crosswire.org/OSIS_Bibles) 2.1.1 (CrossWire, SWORD). Eén
bestand per boek, met de gangbare boekcodes (`01-GEN.usfm`, `GEN.usx`, `44-John.xml`). Elk
USX- en OSIS-bestand is een volledig document en geldig volgens het schema.

De titel van het hoofdstuk is `\ms1` en `<title type="main">`, een kopje `\s1` en `<title>`,
de Godsnaam `\nd HEERE\nd*` en `<divineName>`. Wie er spreekt, gaat niet mee. De
USX-bestanden hebben dezelfde opbouw als de USFM-bestanden: de `style` van een element is de
USFM-markering (`<para style="s1">`, `<char style="nd">`).

De boeken volgen de indeling en de versnummers van de Statenvertaling, gelijk aan de
OpenVertaling. Bij de apocriefe boeken: 3 Ezra is `1ES`/`1Esd`, 4 Ezra is `2ES`/`2Esd`,
Esther (apocrief) is `ESG`/`EsthGr` met de hoofdstukken 10 tot en met 16 (`EsthGr` en niet
`AddEsth`: zo past het boek in de versificatie NRSVA van SWORD). Het Gebed van
Azaria (vers 24–50) en het Gezang in de vuuroven (vers 51–90) staan samen in één bestand
(`S3Y`, `PrAzar`), met hun eigen versnummers.

In de bestanden per boek staat geen versienummer; dat staat in `versie.json` en in
`osis/nldow.conf`.

### De Godsnaam en andere namen

OpenWoord schrijft de Godsnaam als HEERE en de titel als Heere of Heer. Op
openvertaling.nl kiest de lezer zelf hoe hij die leest (HEERE, HEER, JAHWEH, YHWH en andere
vormen; Jezus, Jeshua of Yeshua; Christus of Messias) en de site zet de tekst bij het tonen
om. Hier staat de tekst zoals hij geschreven is.

Wil je de tekst met een van die keuzes al toegepast, gebruik dan de
[API van openvertaling.nl](https://openvertaling.nl/views/api/api.view.html) (gratis, met
een sleutel; `edition=opv`) of de
[downloadpagina](https://openvertaling.nl/views/download/download.view.html) (txt, csv, json,
pdf en epub).

## Versies

OpenWoord wordt doorlopend verbeterd. Elke gepubliceerde wijziging hoogt het versienummer
op. `versie.json` zegt welke versie hier staat.
Deze repository wordt regelmatig bijgewerkt vanaf openvertaling.nl; de geschiedenis van deze
repository laat per vers zien wat er veranderd is.

De tekst op openvertaling.nl is de bron. Deze bestanden worden daaruit gemaakt; een
wijziging die hier rechtstreeks wordt gedaan, gaat bij de volgende export verloren.

## Meewerken

Een fout gezien, of een zin die helderder kan? Dien een voorstel in op
[openvertaling.nl](https://openvertaling.nl): open het vers in OpenWoord en kies "Revisie
voorstellen". Elk voorstel wordt beoordeeld en je krijgt bericht over de uitkomst. Een issue
in deze repository mag ook, of een mail naar
[info@openvertaling.nl](mailto:info@openvertaling.nl).

## Over het project

OpenWoord is een initiatief van William Carey Missions en uitgeverij
Didache, samen met HelderGeluid. Meer op
[openvertaling.nl](https://openvertaling.nl/views/over/over.view.html).

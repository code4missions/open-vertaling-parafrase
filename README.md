# OpenVertaling parafrase

De **OpenVertaling parafrase** geeft de hele Bijbel weer in begrijpelijke, hedendaagse taal:
het Oude en Nieuwe Testament en de apocriefe boeken. Zij hoort bij de
[Open Vertaling](https://github.com/code4missions/open-vertaling) en volgt dezelfde
versindeling, zodat de twee teksten vers voor vers naast elkaar gelegd kunnen worden. Lezen,
zoeken en luisteren kan op [openvertaling.nl](https://openvertaling.nl).

Deze repository bevat de actuele tekst van de parafrase als JSON, en alleen die. De Open
Vertaling zelf, met kanttekeningen, verwijzingen en grondtekst, staat in
[open-vertaling](https://github.com/code4missions/open-vertaling).

## Licentie

De tekst van de OpenVertaling parafrase is **publiek domein**. Je mag hem kopiëren, bewerken,
drukken en verspreiden, ook commercieel, zonder toestemming te vragen. Een bronvermelding
("OpenVertaling parafrase, openvertaling.nl") stellen wij op prijs, maar is niet verplicht.

## Wat staat waar

```
versie.json             het versienummer van deze export, met aantallen
versies.json            alle versies, nieuwste eerst, met wat er wijzigde
boeken.json             de 82 boeken in volgorde, met aantal hoofdstukken en verzen
boeken/<slug>.json      één bestand per boek
```

De `slug` is de naam van het boek in kleine letters zonder spaties: `genesis`, `1samuel`,
`johannes`, `openbaring`. `boeken.json` geeft ze allemaal. `testament` is `OT`, `NT` of `AP`
(de apocriefe boeken). Slugs, hoofdstukken en versnummers zijn gelijk aan die van de Open
Vertaling.

In `versie.json` staan `version` (het versienummer), `publishedAt` (wanneer die versie
verscheen, UTC), `message` (wat er in die versie wijzigde) en de aantallen boeken,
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
                    "text": "Want zo liet God zien dat Hij van de wereld hield: Hij gaf Zijn enige Zoon. …",
                    "html": "<span class=\"god-speaks\"><i>Want zo liet God zien dat Hij van de wereld hield: …</i></span>"
                }
            ]
        }
    ]
}
```

| Veld | Betekenis |
|---|---|
| `title` | De titel van het hoofdstuk (kan `null` zijn). |
| `headings` | De kopjes boven de tekstgedeelten; `verse` is het vers waar het kopje vóór staat. De parafrase heeft eigen kopjes, anders dan de Open Vertaling. |
| `text` | De verstekst als platte tekst. |
| `html` | Dezelfde tekst met opmaak: `<span class="god-speaks">`, `<span class="direct-speech">` en verwante klassen (wie er spreekt), en `<i>`, `<em>`, `<b>`, `<strong>`, `<br>`. |

Wie alleen de tekst nodig heeft, gebruikt `text`.

### De Godsnaam en andere namen

De parafrase schrijft de Godsnaam als HEERE en de titel als Heere of Heer. Op
openvertaling.nl kiest de lezer zelf hoe hij die leest (HEERE, HEER, JAHWEH, YHWH en andere
vormen; Jezus, Jeshua of Yeshua; Christus of Messias) en de site zet de tekst bij het tonen
om. Hier staat de tekst zoals hij geschreven is.

Wil je de tekst met een van die keuzes al toegepast, gebruik dan de
[API van openvertaling.nl](https://openvertaling.nl/views/api/api.view.html) (gratis, met
een sleutel; `edition=opv`) of de
[downloadpagina](https://openvertaling.nl/views/download/download.view.html) (txt, csv, json,
pdf en epub).

## Versies

De parafrase wordt doorlopend verbeterd. Elke gepubliceerde wijziging hoogt het versienummer
op. `versie.json` zegt welke versie hier staat, `versies.json` wat er per versie wijzigde.
Deze repository wordt regelmatig bijgewerkt vanaf openvertaling.nl; de geschiedenis van deze
repository laat per vers zien wat er veranderd is.

De tekst op openvertaling.nl is de bron. Deze bestanden worden daaruit gemaakt; een
wijziging die hier rechtstreeks wordt gedaan, gaat bij de volgende export verloren.

## Meewerken

Een fout gezien, of een zin die helderder kan? Dien een voorstel in op
[openvertaling.nl](https://openvertaling.nl): open het vers in de parafrase en kies "Revisie
voorstellen". Elk voorstel wordt beoordeeld en je krijgt bericht over de uitkomst. Een issue
in deze repository mag ook, of een mail naar
[info@openvertaling.nl](mailto:info@openvertaling.nl).

## Over het project

De OpenVertaling parafrase is een initiatief van William Carey Missions en uitgeverij
Didache, samen met HelderGeluid. Meer op
[openvertaling.nl](https://openvertaling.nl/views/over/over.view.html).

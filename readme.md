# 3d-details-property-mapper

Legger SNACKS-egenskapssett med eksempelverdier direkte på elementforekomster i
IFC-filer. Verktøyet bruker IfcOpenShell og endrer ikke geometri eller originale
inputfiler.

## Oppsett

Prosjektet krever Python 3.12, og fungerer på både Windows og macOS/Linux.

**Windows (PowerShell):**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

**macOS/Linux:**

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -e ".[dev]"
```

Den lokale `.venv`-mappen er ignorert av Git.

## Kjøring

Legg IFC-filer i `ifc-files/input` og kjør:

**Windows:**

```powershell
.\.venv\Scripts\snacks-ifc.exe
```

**macOS/Linux:**

```bash
./.venv/bin/snacks-ifc
```

Ferdige filer skrives med samme filnavn til `ifc-files/output`. Inputfilene blir
liggende uendret. Test mappingen uten å skrive filer med:

**Windows:**

```powershell
.\.venv\Scripts\snacks-ifc.exe --dry-run
```

**macOS/Linux:**

```bash
./.venv/bin/snacks-ifc --dry-run
```

En enkelt fil og en annen output kan angis eksplisitt:

**Windows:**

```powershell
.\.venv\Scripts\snacks-ifc.exe `
	--input .\ifc-files\input\modell.ifc `
	--output .\ifc-files\output\modell.ifc
```

**macOS/Linux:**

```bash
./.venv/bin/snacks-ifc \
	--input ifc-files/input/modell.ifc \
	--output ifc-files/output/modell.ifc
```

## Mapping

Reglene ligger i én YAML-fil per modell i `config/` (for eksempel
`config/SNACKS_Detalj_Overgangsplate.yaml`), og hver fil angir hvilke modeller den
gjelder under `models`. Reglene matcher dekodet IFC-elementnavn med
case-insensitive regex. Alle inputfiler må ha en konfigurasjon, og alle
elementer som ikke er ekskludert bør treffe en regel.

Alle `IfcElement`-forekomster unntatt merknadsobjektene `Merknad` får som
utgangspunkt:

- `BIM_Tverrfaglig`
- `KON_Felles`

I overgangsplatedetaljen får følgende navn i tillegg et fagsett:

| Navn | Egenskapssett |
| --- | --- |
| `Tilbakefylling` | `KON_Løsmasser` |
| `Armering` | `KON_Armering` |
| `Landkar`, `Overgangsplate` | `KON_Betong` |
| `Fuge` | `KON_Fuger` |

En regel kan fjerne et basissett med `exclude_property_sets`. Tilbakefylling
beholder `BIM_Tverrfaglig`, men får `KON_Løsmasser` i stedet for `KON_Felles`:

```yaml
- id: backfill
	name_pattern: '^Tilbakefylling$'
	property_sets:
		- KON_Løsmasser
	exclude_property_sets:
		- KON_Felles
```

Eksisterende direkte egenskapssett fra IFC-filen kan fjernes med
`delete_property_sets`. På toppnivå gjelder dette alle valgte elementer, og inne
i en regel gjelder det bare elementer som matcher regelen. Dette brukes for å
rydde bort visningsstøy som `Tekla Common`, `Tekla Quantity`, `Pours`,
`*BaseQuantities` og `Pset_*Common` før SNACKS-settene skrives:

```yaml
delete_property_sets:
	- Tekla Common
	- Tekla Quantity
	- SlabBaseQuantities
	- Pset_SlabCommon

rules:
	- id: foundation
		name_pattern: '^Fundament$'
		property_sets:
			- KON_Betong
		delete_property_sets:
			- Vendor_Foundation_Pset
```

Objekter som asfalt (`Bindlag`, `Slitelag`), fuktisolering (`Membran`, `Primer`)
og slanger får foreløpig bare de to felles settene fordi SNACKS-katalogen ikke
har passende fagsett for disse.

Verdier kan overstyres i samme konfigurasjon. `default_values` gjelder alle
elementer som får det angitte basissettet, mens `rules[].values` bare gjelder
elementer som matcher regelen. En regelverdi vinner over en standardverdi:

```yaml
default_values:
	KON_Felles:
		'KON.30 - Plasseringsprioritet': '2 - Virker for 1'

rules:
	- id: transition-slab
		name_pattern: '^Overgangsplate$'
		property_sets:
			- KON_Betong
		values:
			KON_Felles:
				'KON.10 - Konstruksjonsinndeling': Underbygning
				'KON.11 - Konstruksjonsdel': Landkar
				'KON.13 - Elementnavn': Overgangsplate
```

Egenskapssettet må være tilordnet som basissett eller av den aktuelle regelen.
Egenskapsnavn og datatype valideres mot den låste SNACKS-katalogen før IFC-modellen
endres. Alle obligatoriske egenskaper som skrives må ha verdi i YAML.

## SNACKS-katalog

Katalogen lastes fra SnacksDto release `0.1.0-alpha` og caches i
`.cache/snacks-0.1.0-alpha.json`. Verktøyet godtar bare filen med den låste
SHA-256-verdien:

```text
33f4601aa617c63323a87fc8a508328bd3fa118cb4520fa728df064cdbe8020d
```

Sett fra SNACKS V1.1 som mangler i denne utgaven, ligger i
`src/property_mapper/catalog_supplement.json` og leses sammen med katalogen. I dag
gjelder det bare `KON_Rekkverk`. Når en ny låst katalog inneholder settet, fjernes det
fra tilleggsfilen. Verktøyet stopper hvis samme sett finnes begge steder og er i bruk.

En lokal, identisk katalogfil kan angis med `--catalog`. Bare svarte,
obligatoriske egenskaper brukes. Grå, valgfrie egenskaper hoppes over. Katalogen
brukes til navn, datatype og obligatorisk-status; faktiske IFC-verdier leses fra
YAML-konfigurasjonen.

Kjøringen stopper før IFC-endring dersom et obligatorisk felt mangler YAML-verdi,
katalogen har feil checksum eller konfigurasjonen er ugyldig.

## Oppdatering og validering

Eksisterende direkte SNACKS-sett oppdateres. De dupliseres ikke ved gjentatt
kjøring. Typebaserte egenskapssett regnes ikke som direkte occurrence-sett.

Output skrives først til en midlertidig fil, åpnes på nytt og valideres før den
erstatter endelig output. For overgangsplatemodellen forventes:

| Egenskapssett | Antall elementer |
| --- | ---: |
| `BIM_Tverrfaglig` | 19 |
| `KON_Felles` | 17 |
| `KON_Løsmasser` | 2 |
| `KON_Armering` | 2 |
| `KON_Betong` | 2 |
| `KON_Fuger` | 1 |

## Utvikling

**Windows:**

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m ruff format --check .
```

**macOS/Linux:**

```bash
./.venv/bin/python -m pytest
./.venv/bin/python -m ruff check .
./.venv/bin/python -m ruff format --check .
```

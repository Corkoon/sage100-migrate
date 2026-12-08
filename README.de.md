# sage100-migrate

Werkzeuge, um Stammdaten aus einer Sage-100-Installation in die Importformate
deutscher Mittelstandssysteme zu bringen.

*[English version](README.md)*

Entstanden aus einer echten Migration: ein Dreipersonenbetrieb im
Industriehandling, der von einer Sage-100-Installation ohne Wartung
wegmusste — mit rund zwanzig Jahren gewachsener Stammdaten, ohne IT-Abteilung
und ohne Budget für eine Migrationsberatung. In genau dieser Lage sitzen viele
kleine deutsche Unternehmen. Das hier ist das, was wir dabei gelernt haben, in
wiederverwendbarer Form.

Es ist kein Produkt und keine vollständige Migration, sondern die Handvoll
Teile, die schwieriger waren als gedacht — und die Fallstricke, die man vorher
kennen sollte.

## Inhalt

| Modul | Aufgabe |
| --- | --- |
| `sage` | Sage-100-Exporte mit der richtigen Kodierung lesen |
| `normalise` | Telefonnummern reparieren, Namen zu Suchschlüsseln falten |
| `merge` | Doppelte Adresssätze feldweise zusammenführen |
| `target` | Importdateien schreiben, die der Zielvorlage byteweise entsprechen |
| `checks` | Probleme vor dem Import finden, nicht danach |
| `config` | Firmenspezifisches aus dem Code heraushalten |

## Installation

Python 3.11 oder neuer (wegen `tomllib`). Keine Fremdbibliotheken.

```bash
git clone https://github.com/<du>/sage100-migrate
cd sage100-migrate
python -m pytest        # 33 Tests, ohne Netz, ohne Download
```

## Benutzung

```bash
# Was steckt überhaupt in diesem Export?
python -m sage100migrate inspect examples/kunden_export.csv

# Was geht beim Import schief?
python -m sage100migrate check examples/artikel_export.csv \
    --config config/example.toml \
    --number-field Artikelnummer --price-field Verkaufspreis

# Importdatei schreiben
python -m sage100migrate convert examples/kunden_export.csv \
    --template examples/ziel_vorlage.csv \
    --out kunden_import.csv \
    --config config/example.toml --id-field Kundennummer
```

Unter `examples/` liegen erfundene Daten in den echten Formen, alle drei
Befehle laufen sofort.

## Die vier Dinge, die am meisten Zeit gekostet haben

### 1. Die Kodierung ist cp1252, nicht latin-1

Sage 100 schreibt Windows-ANSI. latin-1 dekodiert zwar jedes Byte ohne Fehler,
bildet aber den Bereich `0x80`–`0x9F` auf Steuerzeichen ab. Eurozeichen,
typografische Striche und Anführungszeichen kommen dann als unsichtbarer Müll
an — und fallen erst Wochen später im neuen System auf.

### 2. Die Kopfzeile des Zielsystems nicht aus der Doku abtippen

Lade die Beispieldatei des Zielsystems herunter und gib ihre erste Zeile
byteweise wieder. Importformate tragen Details, die nirgends dokumentiert
sind: eine UTF-8-BOM, die da sein muss oder nicht da sein darf, LF gegen CRLF,
Spaltennamen, die von der Beschriftung in der Oberfläche abweichen — und
Spaltenreihenfolgen gegen jede Konvention. Lexware Office stellt im
Kundenimport den **Ort vor die PLZ**. Niemand warnt davor; die Daten landen
einfach im falschen Feld.

`Template` lernt all das aus der Beispieldatei, erzwingt es und liest das
Ergebnis zur Kontrolle wieder ein.

### 3. „Der vollständigste Satz gewinnt" verliert Daten

Ein Kunde, der seit zwanzig Jahren im System steht, hat meist mehrere
Adresssätze: einer trägt die Straße, der nächste die E-Mail, ein dritter wurde
von einem Kollegen unter leicht abweichendem Namen angelegt. Wer den
vollständigsten Satz nimmt, wirft weg, was die anderen hatten.

`merge` bewertet jedes Feld jedes Kandidaten und nimmt den besten Wert **je
Feld**. Die Bewertung gibt es wegen eines konkreten Falls: ein Satz trug eine
Adresse ohne `@` — unbrauchbar — und sein Zwilling die gültige. Der kaputte
Wert saß auf dem volleren Satz und gewann. Feldweises Zusammenführen hat sechs
E-Mail-Adressen und vier Telefonnummern gerettet, die satzweises Vorgehen
stillschweigend verworfen hatte.

Der Index schlüsselt über den Matchcode **und** über Name plus PLZ und liefert
die **Vereinigung** beider. Den zweiten Schlüssel nur als Rückfallebene zu
behandeln war der ursprüngliche Fehler.

### 4. Eine Prüfung, die zu oft Alarm schlägt, ist schlechter als keine

Die erste Fassung der Plausibilitätsprüfungen lieferte 783 Befunde. Rund neun
von zehn waren korrekte Daten, die nur merkwürdig aussahen: führende Nullen,
interne Variantenzähler, Modellnamen mit einer Einheit darin. 783 Befunde
liest niemand — also las niemand einen einzigen.

Mit Unterdrückungsregeln und Aggregation blieben 59 übrig, und jeder davon war
es wert: darunter sechs Artikelnummern, die zweimal zu unterschiedlichen
Preisen existierten.

## Was dieses Werkzeug bewusst nicht tut

Es rät keinen fehlenden Preis aus einer ähnlichen Artikelnummer.

Die Versuchung ist groß, wenn 149 Artikel keinen Preis haben und die Nummern
systematisch aussehen. Wir haben es versucht: Vier Größen eines Produkts
teilten sich einen Präfix und unterschieden sich nur im Suffix — tolerantes
Matching gab allen vieren denselben Preis. Eine andere Reihe traf komplett die
Nachbarreihe. Der Fehler ist unsichtbar, bis ein Kunde falsch berechnet wird.

Ein fehlender Preis ist eine Frage, die jemand beantworten muss. Ein falscher
Preis ist ein Verlust.

## Konfiguration

Alles Firmenspezifische — Korrekturen, Schwärzungen, Ausschlussmuster,
Spaltenzuordnung, Einheiten — steht in einer TOML-Datei, siehe
`config/example.toml`. Im Code stecken keine Firmendaten, und deine sollten
auch nicht in die Versionsverwaltung.

Korrekturen in der Konfiguration statt per Hand im Export zu pflegen ist
wichtiger, als es klingt: nur so lässt sich die Migration jederzeit aus den
Originaldateien neu durchlaufen. Und das wirst du brauchen, denn beim dritten
Anlauf findest du noch etwas.

## Stand

Version 0.1.0, aus einer Migration herausgelöst. Die Voreinstellungen zielen
auf Sage 100 als Quelle und deutsche Buchhaltungsprodukte als Ziel; die
Feldnamen sind deutsch, weil die Exporte es sind.

Beiträge für weitere Quellsysteme oder Zielvorlagen sind willkommen,
besonders mit einer echten Exportform statt einer gedachten.

## Lizenz

MIT, siehe [LICENSE](LICENSE).

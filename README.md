# sage100-migrate

Tools for moving master data out of a Sage 100 installation and into the
import formats German SME accounting and ERP systems expect.

*[Deutsche Fassung](README.de.md)*

This came out of one real migration: a three-person industrial handling
company moving off a Sage 100 installation that no longer receives updates,
with roughly twenty years of accumulated master data, no IT department and no
budget for a migration consultant. A lot of small German companies are sitting
in exactly that position. This is what we learned, made reusable.

It is not a product and it is not a complete migration. It is the handful of
pieces that turned out to be harder than expected, and the traps worth knowing
about before you start.

## What's in it

| Module | What it does |
| --- | --- |
| `sage` | Read Sage 100 exports with the right encoding |
| `normalise` | Repair telephone numbers, fold names into match keys |
| `merge` | Merge duplicate address records field by field |
| `target` | Write import files that match the target's own sample byte for byte |
| `checks` | Find the problems before the import, not after |
| `config` | Keep every company-specific value out of the code |

## Install

Requires Python 3.11 or newer (for `tomllib`). No third-party dependencies.

```bash
git clone https://github.com/<you>/sage100-migrate
cd sage100-migrate
python -m pytest        # 33 tests, no network, no fixtures to download
```

## Use

```bash
# What is actually in this export?
python -m sage100migrate inspect examples/kunden_export.csv

# What will break if I import it?
python -m sage100migrate check examples/artikel_export.csv \
    --config config/example.toml \
    --number-field Artikelnummer --price-field Verkaufspreis

# Write the import file
python -m sage100migrate convert examples/kunden_export.csv \
    --template examples/ziel_vorlage.csv \
    --out kunden_import.csv \
    --config config/example.toml --id-field Kundennummer
```

The `examples/` directory holds invented data in the real shapes, so all three
commands run out of the box.

## The four things that cost us the most time

### 1. The encoding is cp1252, not latin-1

Sage 100 writes Windows ANSI. latin-1 decodes every byte without complaining,
but it maps the `0x80`–`0x9F` range to control characters. A Euro sign, a
typographic dash or curly quotes come through as invisible junk that only
surfaces weeks later, inside the new system. Use cp1252, and run
`sniff_encoding` if you are not sure what you have.

### 2. Do not type the target's header out of the documentation

Download the target system's own sample file and reproduce its first line byte
for byte. Import formats carry details nobody documents: a UTF-8 byte order
mark that must be present, LF against CRLF, a column name that differs from
the label in the interface — and column orders that contradict every
convention. Lexware Office puts the town *before* the postcode in its customer
import. Nothing warns you; the data simply lands in the wrong fields.

`Template` learns all of that from the sample file, enforces it, and reads the
result back to check it before you ever open the target system.

### 3. "The most complete record wins" loses data

A customer that has been in the system for twenty years usually has several
address records. One carries the street, another carries the email, a third
was created by a colleague under a slightly different name. Picking the
fullest record throws away whatever the others held.

`merge` scores every field of every candidate and takes the best value per
field. The scoring exists because of a specific case: one record held
`ab.nordtech.example` — no `@`, unusable — and its twin held
`ab@nordtech.example`. The broken one sat on the fuller record and won.
Field-wise merging recovered six email addresses and four telephone numbers
that a record-wise merge had silently dropped.

The index keys on both the match code *and* name-plus-postcode, and returns
the **union**. Treating the second key as a fallback was the original bug:
records reachable only by the second key were never consulted.

### 4. A check that cries wolf is worse than no check

The first version of the plausibility checks produced 783 findings. Around
nine out of ten were correct data that merely looked odd: leading zeros,
internal variant counters, model names that happened to contain a unit
abbreviation. Nobody reads 783 findings, so nobody read any of them.

After adding suppression hooks and aggregating repeated findings, the same run
produced 59 — and every one of them was worth looking at, including six part
numbers that existed twice at different prices.

`summarise` collapses any check that fires more than `collapse_above` times
into a single counted line. Tune it down, not up.

## One thing this deliberately does not do

It will not guess a missing price from a similar part number.

The temptation is obvious when 149 articles have no price and the numbers look
systematic. We tried it. Four different sizes of one product shared a prefix
and differed only in a suffix, so tolerant matching gave all four the same
price. Another series matched a neighbouring series entirely. The errors are
invisible until a customer is invoiced.

An empty price is a question someone has to answer. A wrong price is a loss.

## Configuration

Everything company-specific — corrections, redactions, exclusion patterns,
column mappings, unit translations — lives in a TOML file. See
`config/example.toml`. The code ships with no company's data in it, and yours
should stay out of version control too.

Recording corrections in configuration rather than editing the export by hand
matters more than it sounds: it means the whole migration can be re-run from
the original files at any point, which you will need, because you will find
something wrong on the third attempt.

## Scope and status

Version 0.1.0. Extracted from one migration, so the defaults lean towards
Sage 100 as the source and German accounting products as the target. The field
names in `DEFAULT_RULES` and the example configuration are German because the
exports are.

Pull requests adding other source systems or target templates are welcome,
particularly if you bring a real export shape rather than a hypothetical one.

## Licence

MIT. See [LICENSE](LICENSE).

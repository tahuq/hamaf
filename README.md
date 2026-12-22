# viquf

Barcode check digit validator: viquf verifies product and book identifiers in a list and pinpoints likely typing errors.

## Bad codes are expensive

A single mistyped digit in a product catalogue means a scan that fails at the till or an order for the wrong item. The last digit exists to catch this, yet spreadsheets import these numbers without looking.

## Usage

```sh
viquf 4006381333931
viquf --column sku catalogue.csv
viquf --complete 978030640615
```

The `--complete` form computes the missing final digit.

## Supported schemes

| Scheme | Length | Weights |
|---|---|---|
| EAN-13 | 13 | alternating 1 and 3 |
| UPC-A | 12 | alternating 3 and 1 |
| EAN-8 | 8 | alternating 3 and 1 |
| ISBN-10 | 10 | 10 down to 1, modulo 11 |
| GTIN-14 | 14 | alternating 3 and 1 |

## Error hints

When a check fails, viquf tries single digit substitutions and adjacent swaps and lists the candidates that would pass. There are always several, so none is applied automatically. If a second file of known codes is supplied with `--catalogue`, candidates present in it are listed first, which usually identifies the intended one.

## Spreadsheet damage

Spreadsheets drop leading zeros and turn long numbers into scientific notation. Both are detected. A twelve digit value that validates after restoring a zero is reported as such, while a value in exponent form is unrecoverable and labelled that way.

## What passing means

A valid checksum says the number is well formed, not that it is assigned to any product. Some transpositions also pass, specifically swaps of neighbouring digits that differ by five. The documentation says this so that nobody treats the check as proof.

## Prefixes

The leading digits indicate the numbering organisation and not the country of manufacture. Internal-use ranges are warned about when they show up in vendor data.

## Reporting and results

A table records line, code, detected type and outcome. Zero is all good, one is at least one bad code, two is a missing field.

## Converting

Older ISBNs can be upgraded with the standard prefix; downgrading is possible solely for 978 numbers.

## Installing

One offline file with nothing to set up.

## Patterns across failures

On big inputs a breakdown reveals the dominant fault. A cluster of identical problems implicates a pipeline rather than people, such as one vendor feed truncating every value.

## Scanned labels

Images are not decoded. Capture the digits with a scanner and supply them as input.

## Separators

Formatting separators are stripped for the arithmetic while the report shows what you typed. Anything else is an error, located precisely. The letter X is legal solely as the last character of an old ISBN.

## Duplicates

Valid but duplicated values are flagged, since one code on two items confuses sales systems.

## Speed

Large files process quickly; only the seen codes are held.

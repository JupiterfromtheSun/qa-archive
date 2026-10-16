# Locale Conventions Reference

A QA-oriented reference for designing tests around locale-dependent data.

## Core principle

A country is not always equivalent to a locale. Test expectations can vary by language, region, script, calendar, and user preference.

Examples:

- `en-US` and `en-GB` can differ in date order.
- Uzbek may appear in Latin or Cyrillic script.
- A single country may support multiple languages with different display conventions.

## Date

Validate:

- YMD / MDY / DMY order
- separator (`/`, `-`, `.`, localized characters)
- zero padding
- abbreviated vs full month names
- weekday position
- localized long date forms
- date range separator

Representative patterns:

| Locale | Example pattern |
| --- | --- |
| en-US | M/d/y |
| en-GB | dd/MM/y |
| ja-JP | y/M/d or y年M月d日 |
| vi-VN | d/M/y |
| de-DE | dd.MM.y |

Treat these as test examples, not a replacement for current locale data sources such as CLDR.

## Time

Validate:

- 12-hour vs 24-hour clock
- AM/PM markers
- separator (`:` or `.` where applicable)
- seconds display
- combined date-time format
- timezone conversion

Also test behavior when OS/device timezone differs from account or service timezone.

## Number formatting

Validate decimal and grouping separators independently.

Typical examples:

| Convention | Example |
| --- | --- |
| decimal `.`, grouping `,` | `123,456.789` |
| decimal `,`, grouping `.` | `123.456,789` |
| decimal `,`, grouping space | `123 456,789` |

Test parsing as well as display. A value that renders correctly can still be misinterpreted during input, import, filtering, or export.

## Currency

Validate:

- symbol
- ISO currency code
- symbol position
- spacing
- decimal digits
- grouping
- negative values
- ambiguous symbols such as `$` and `¥`

Examples of currencies worth including in representative coverage:

- KRW
- USD
- GBP
- EUR
- JPY
- CNY
- VND
- IDR
- RUB
- BRL
- THB
- UZS

## Address

Do not assume a single global address schema.

Verify:

- field order
- optional/required region fields
- postal code format
- building/street order
- multi-line representation
- local-script and Latin-script input
- API serialization and re-display

Commerce forms should avoid forcing every locale into a US-style `street / city / state / ZIP` model.

## Phone number

Validate separately:

- country calling code
- trunk prefix
- area/mobile prefix
- local format
- international format
- spaces, hyphens, and parentheses
- normalization before persistence or API transmission

## Units of measure

Check both translated names and symbols.

Examples:

- temperature: `°C`, `°F`
- electrical: `V`, `A`, `W`, `kW`
- speed: `km/h`, `mph`
- length/weight based on target markets

## Calendar, weekday, and month names

Test:

- full and abbreviated month names
- full and abbreviated weekday names
- first day of week
- localized calendars when product requirements include them
- date picker rendering

## Recommended source of truth

Historical QA references are useful for finding risk areas, but expected values should be checked against the product's current locale implementation and authoritative/up-to-date standards such as Unicode CLDR, ICU, ISO standards, or platform APIs.
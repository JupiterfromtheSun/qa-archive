# Collation and Search QA Guide

Locale-aware sorting and search are common failure points in global services because visual rendering can look correct while comparison logic is wrong.

## What to test

### Case

Compare values such as:

- `file`
- `File`
- `FILE`

Confirm whether sorting and search are case-sensitive according to product requirements.

### Diacritics

Use pairs such as:

- `e` / `é`
- `a` / `ä`
- `c` / `ç`

Check both exact search and normalized search behavior.

### Width

For Japanese or legacy data flows, include full-width and half-width forms where relevant.

Example:

- `カ`
- `ｶ`

### Kana type

When Japanese text is in scope, test Hiragana and Katakana comparison rules.

Examples:

- `か`
- `カ`
- `が`
- `ガ`

### Mixed scripts

Include mixed datasets rather than testing scripts independently.

Example groups:

- Latin
- Hangul
- Han characters
- Kana
- Cyrillic
- Vietnamese Latin characters with diacritics
- symbols and emoji

## Locale-specific collation

Do not treat Unicode code-point order as the expected user-facing sort order.

A useful test design compares the same input data under multiple locales and records whether the output differs as intended.

Suggested locales for representative coverage:

- `en-US`
- `ko-KR`
- `ja-JP`
- `vi-VN`
- `ru-RU`
- locales using alternative scripts such as Uzbek Latin/Cyrillic when relevant

## Search scenarios

Verify:

- exact match
- partial match
- prefix match
- case-insensitive match
- accent-insensitive match if supported
- normalization of composed/decomposed Unicode
- full-width/half-width normalization if supported
- cross-script transliteration only if explicitly supported

## Filter scenarios

A filter can fail even when search succeeds. Check:

- equality filters
- starts-with/contains filters
- alphabetical ranges
- server-side vs client-side filtering
- exported filter results

## Emoji and symbols

If emoji or symbols can appear in user-generated content, product/catalog names, tags, or metadata, include them in sort/search datasets.

Examples:

- `😀`
- `⭐`
- `©`

The expected ordering should be based on product requirements or the actual collation library, not intuition.

## Backend/API checks

When the UI and API use different implementations, compare their results.

- identical query produces identical result set
- sort order is consistent between API and UI
- pagination does not introduce duplicated or missing records when collation changes
- database collation matches service expectations
- locale parameter is propagated correctly

## Regression risk

Re-test collation/search when any of the following changes:

- database engine or collation
- ICU/CLDR/runtime version
- search engine configuration
- locale fallback logic
- Unicode normalization logic
- index rebuild or migration

## Practical QA pattern

Maintain one compact multilingual fixture dataset and run it through sort, search, filter, persistence, API, export, and re-import. This reveals inconsistencies more efficiently than creating unrelated test data for each feature.
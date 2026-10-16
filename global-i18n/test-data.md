# Multilingual Test Data Guide

Reusable representative data for internationalization QA.

## Design goal

A good i18n fixture should reveal failures in rendering, input, persistence, search, sorting, export, and backend processing with a small dataset.

## Representative strings

### Basic Latin

- `Sample Product`
- `file`
- `File`

### Extended Latin

- `café`
- `français`
- `straße`
- `đạo`
- `sữa`
- `chỗ`

### Korean

- `가나다`
- `상품명`
- `학교`

### Japanese

- `か`
- `が`
- `カ`
- `ガ`
- `ｶ`
- `商品名`

### Chinese

- `成员`
- `商品名称`

### Cyrillic

- `август`
- `Саке́`
- `сожитель`

### Emoji and symbols

- `😀`
- `⭐`
- `©`

## Boundary cases

Include when relevant:

- leading/trailing whitespace
- multiple consecutive spaces
- punctuation
- apostrophes
- combining characters
- composed/decomposed Unicode forms
- supplementary-plane characters
- mixed-script values
- very long translated strings
- line breaks

## Suggested fixture

A compact reusable set can combine values such as:

```text
abc
Abc
café
äbc
가나다
学校
か
カ
ｶ
成员
sữa
август
😀
⭐
```

Run the same dataset through:

1. input
2. save/reload
3. search
4. filter
5. ascending/descending sort
6. API retrieval
7. CSV/Excel export
8. re-import

## Commerce-focused data

Add domain-specific examples:

### Product names

- `Classic T-Shirt`
- `クラシックTシャツ`
- `클래식 티셔츠`
- `Áo thun cổ điển`

### Price values

Use one numeric value with multiple locale displays rather than changing the underlying number.

Example value: `123456.79`

Possible displays depending on locale and currency:

- `$123,456.79`
- `123.456,79 €`
- `¥123,457`
- `123 456,79` with an appropriate currency representation

### Addresses

Maintain examples with different structural orders, including:

- East Asian address order
- US-style city/state/postal code
- European postal code/city arrangements
- multi-line Southeast Asian addresses

Do not use real personal addresses in public test repositories.

## Data safety

Fixtures in this repository should be synthetic or publicly documented examples. Never commit customer names, production addresses, account identifiers, internal URLs, or proprietary production datasets.
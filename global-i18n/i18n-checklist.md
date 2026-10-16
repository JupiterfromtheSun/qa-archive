# Internationalization QA Checklist

A reusable checklist for validating internationalized software across locales, languages, scripts, and regional conventions.

## 1. Pre-test checks

- Confirm supported locales, languages, and scripts.
- Confirm the application encoding strategy, preferably Unicode/UTF-8.
- Confirm locale detection and fallback behavior.
- Confirm locale data source and libraries such as ICU or CLDR when applicable.
- Confirm translatable resources are externalized from source code.
- Confirm a single executable/codebase supports multiple locales where intended.

## 2. Installation and startup

- Verify installation and removal under target locales.
- Verify file paths containing non-ASCII characters.
- Verify the application starts correctly when OS language or locale differs from the product language.
- Verify unsupported locale fallback behavior.
- Verify language changes after installation or first launch.

## 3. Unicode and text input

Test representative characters from each supported script family.

- Latin and extended Latin
- Cyrillic
- CJK
- Complex scripts
- Bidirectional scripts
- Emoji and supplementary-plane characters

Verify:

- input and display
- copy, cut, and paste
- delete and edit
- drag and drop where supported
- search
- filtering
- persistence after save/reload
- import/export

## 4. IME and multibyte input

- Verify IME activation in editable controls.
- Verify IME is disabled in controls that should not accept text.
- Verify conversion/composition behavior.
- Verify IME state after navigation, dialogs, and focus changes.
- Verify backspace/delete operates on complete characters rather than corrupting multibyte text.

## 5. Locale conventions

Verify locale-aware presentation and processing for:

- date
- time
- timezone
- decimal separator
- grouping separator
- currency
- address
- phone number
- postal code
- units of measure
- calendar
- weekday/month names

Do not infer locale rules from country alone. Language, region, and script can each change the expected result.

## 6. Sorting, search, and comparison

- Verify locale-aware ascending/descending sort.
- Verify case handling.
- Verify accents and diacritics.
- Verify full-width and half-width characters.
- Verify Hiragana/Katakana behavior when relevant.
- Verify mixed-script data.
- Verify emoji and symbols where sorting is user-visible.
- Verify search normalization rules match product requirements.

## 7. Localizability

- Check text expansion does not clip or overlap UI.
- Check wrapping and truncation rules.
- Check controls can display multibyte and supplementary characters.
- Check layouts remain usable with long translated text.
- Check hard-coded strings, images, and locale-dependent resources.

## 8. Web and commerce additions

For modern web and commerce products also verify:

- localized product names and option values
- price and currency formatting
- tax-inclusive/exclusive labels
- address validation and shipping forms
- localized search and sorting
- locale-specific filters
- catalog import/export
- API payload encoding
- timezone-sensitive order or promotion dates
- CSV/Excel export of multilingual data

## Test design note

Prefer small, representative datasets that exercise different Unicode and locale behaviors rather than testing only translated UI labels. A multilingual UI can appear correct while search, sort, persistence, export, or backend processing still fails.
# Translating PanPlay (Legacy PHP language system)

This is the translation guide for the **legacy PHP language system used by PanPlay up to and including PanPlay 0.1.1.0 Everlasting, Build 1030**.

Everlasting is the final release built around PanPlay's Bootstrap interface. It remains available as a long-term release while the next PanPlay generation is developed. This page explains how to improve an Everlasting translation, add a language, test the result, and avoid the encoding problems that can silently damage a legacy language file.

> [!NOTE]
> PanPlay 1.0 is planned to use a new, data-only translation format based on JSON instead of executable PHP language files. Its final i18n contract is still being designed and will receive a separate guide. Do not use this legacy guide as the specification for new PanPlay 1.0 translation files.

## Why this guide remains available

Everlasting is intended to remain usable and maintained beyond the transition to the new interface generation. Existing installations may therefore continue to need corrected or expanded translations.

The PHP language system works, but it also has a sharp edge: a damaged quote, comma, or array declaration can cause a PHP parse error and prevent the affected request from loading. A JSON-based system will keep translation data separate from executable PHP and will allow the future loader to reject a damaged locale more gracefully. Invalid JSON will still need validation, but it should not become executable application code.

Until the new system and its documentation are released, use this guide only for Everlasting and other compatible legacy releases. The current support status of a release is listed on the [PanPlay version overview](https://play.pangom.net/version-all/).

> [!IMPORTANT]
> Every PanPlay language file is UTF-8. Keep all Unicode characters literal. Do not convert text to Latin-1, do not use `\uXXXX` escapes, and do not replace normal characters with HTML entities.

## How PanPlay translations are organized

Translations are deliberately split by ownership. General interface text belongs to the core, while extension-specific text stays with the extension that uses it.

| Scope | Language file location | PHP array |
| --- | --- | --- |
| PanPlay core and shared interface | `Releases/0-1-1-0/1030/engine/lang/<language-code>.php` | `$lang` |
| laut.fm extension | `Releases/0-1-1-0/1030/engine/extensions/laut/lang/<language-code>.php` | `$ext_lang` |
| Baseaudio extension | `Releases/0-1-1-0/1030/engine/extensions/baseaudio/lang/<language-code>.php` | `$ext_lang` |

For example, the complete French translation currently consists of these three files:

```text
engine/lang/fr.php
engine/extensions/laut/lang/fr.php
engine/extensions/baseaudio/lang/fr.php
```

This separation is important. A complete core translation does not automatically translate an extension. When adding a language, create or update the matching file in every active scope.

## Currently registered language codes

PanPlay currently registers the following interface language codes:

| Language | Code | Language | Code |
| --- | --- | --- | --- |
| Danish | `da` | Dutch | `nl` |
| Dutch (Belgium) | `nl-be` | English | `en` |
| English (United Kingdom) | `en-uk` | English (United States) | `en-us` |
| French | `fr` | German | `de` |
| German (Austria) | `de-at` | German (Switzerland) | `de-ch` |
| Hindi | `hi` | Italian | `it` |
| Spanish | `es` | Spanish (Argentina) | `es-ar` |
| Spanish (Latin America) | `es-la` | Spanish (Mexico) | `es-mx` |
| Chinese | `zh` | Simplified Chinese | `zh-hans` |

Language codes are lowercase and use a hyphen for regional variants. PanPlay also normalizes underscores to hyphens when reading a requested code.

Regional files may reuse the base language where the wording does not differ. They should still remain complete language files so that a regional interface never becomes a mixture of languages after new strings are added.

## Before you start

1. Work from the Everlasting source in `Releases/0-1-1-0/1030`, or from a newer dedicated Everlasting maintenance revision when one is explicitly published.
2. Use the English files as the structural reference.
3. Use an editor that can read and save UTF-8 without changing the encoding.
4. Decide whether you are updating an existing language or proposing a new language code.
5. Do not translate directly in generated, cached, minified, or vendored files.

For a new legacy language, copy the corresponding `en.php` file in each of the three Everlasting language folders and rename the copies to the new language code. Do not copy files from `_currentdevcandidate`: that directory belongs to the developing successor generation and its translation architecture may change.

## The mandatory UTF-8 header

Every language file starts with this comment block:

```php
<?php
/*
 * PanPlay language file
 *
 * ENCODING: UTF-8 only.
 * Read and save this file as UTF-8. Keep Unicode characters literal.
 * Do not replace them with escaped code points, HTML entities, or Latin-1.
 * After every edit, verify that the integrity line below is still readable.
 *
 * INTEGRITY CHECK: æøå | ñáéíóú | 你好世界 | नमस्ते | مرحبا | äöüß
 */
```

Read this header before editing a language file. After saving, confirm that the integrity line still appears exactly as shown. If text such as `Ã¤`, `Ã©`, `à¤`, or `ï¿½` appears, the file has been damaged by an encoding conversion and must be corrected before it is submitted.

Do not remove or translate the header. It is both an instruction and a quick integrity test.

## What to translate

A core file uses this structure:

```php
$lang = array(
    'welcome' => 'Welcome',
    'close' => 'Close',
);
```

An extension file uses the same key/value model but stores its strings in `$ext_lang`:

```php
$ext_lang = array(
    'trackhistory_modal_title' => 'Track history',
    'playwith_navbar_title' => 'Switch player',
);
```

Translate only the value on the right-hand side:

```php
'close' => 'Fermer',
```

Do not change the key on the left:

```php
// Wrong: the application no longer knows this key.
'fermer' => 'Fermer',
```

Keep the existing array name, key order, comments, commas, and PHP structure. A small translation change should not reformat the entire file.

## Apostrophes, placeholders, and markup

### Apostrophes

Most PanPlay language values use single-quoted PHP strings. Escape an apostrophe with a backslash:

```php
'example' => 'L\'interface PanPlay',
```

An unescaped apostrophe ends the string and causes a PHP syntax error.

### Placeholders

Some strings contain placeholders such as `%s`. They are replaced by PanPlay at runtime.

```php
'example' => 'Playing %s',
```

Preserve every placeholder exactly. The translated sentence may move a placeholder to a more natural position, but its spelling and the number of placeholders must not change.

### HTML inside a translation

A few values intentionally contain HTML, for example a language badge or branded phrase:

```php
'current_language' => '<span class="badge bg-danger">EN</span> English (International)',
```

Translate the visible words, but preserve required tag names, attributes, quotation marks, and closing tags. Do not convert literal non-ASCII letters into HTML entities.

### URLs and technical names

Keep URLs, file names, query parameter names, product names, and other technical identifiers unchanged unless the value is explicitly meant to point to a language-specific destination.

## Language selection and fallback behavior

PanPlay can choose a language from several sources:

1. A valid `hl` URL parameter, such as `?hl=fr`.
2. A previously stored language cookie.
3. The browser's `Accept-Language` preference, when automatic detection is enabled by the instance.
4. The instance default language.
5. English if the configured default is unavailable.

An explicit valid `hl` parameter is ultimately honored. Adding `remember=1` stores that selection in the `lang` cookie for 30 days.

If a requested regional file does not exist during browser-language detection, PanPlay tries the two-letter base language. For example, an unavailable regional French code can fall back to `fr` when `fr.php` exists.

Some later development interfaces provide runtime fallback text for missing keys. Everlasting translators should not rely on this behavior: every supported legacy language file should contain the complete expected key set.

## Adding a new legacy language

Adding a language requires more than one translated file:

1. Choose a normalized code such as `pt` or `pt-br`.
2. Copy the Everlasting English core file to `engine/lang/<code>.php`.
3. Copy the Everlasting English laut.fm file to `engine/extensions/laut/lang/<code>.php`.
4. Copy the Everlasting English Baseaudio file to `engine/extensions/baseaudio/lang/<code>.php`.
5. Translate the values in all three files.
6. Keep the mandatory header and integrity line unchanged.
7. Ask a maintainer to register the code and its visible name in the Everlasting language selector.
8. Test both extensions and the shared interface with `?hl=<code>`.

Contributors should avoid making unrelated core changes merely to add a language. It is acceptable to submit the language files and state the requested code and display name in the pull request so a maintainer can complete the registration.

## Updating an existing translation

When PanPlay gains new interface strings, compare the keys in the target file with the matching English source file. Add only the missing keys and review changed English wording for meaning changes.

Do not assume that two files are complete simply because they have a similar number of lines. Compare array keys. Regional variants should be checked separately.

Remember to inspect all three scopes:

```text
Core
laut.fm extension
Baseaudio extension
```

## Testing a translation

Use an Everlasting installation and select the language through `hl`. The following examples assume that Everlasting is installed at the local `/oop/` web root.

### Shared interface or no source

```text
http://localhost/oop/?hl=fr
```

### laut.fm extension

```text
http://localhost/oop/?lfmstream=eins&hl=fr
```

### Baseaudio extension

```text
http://localhost/oop/?webstream=https%3A%2F%2Fexample.com%2Faudio.mp3&hl=fr
```

Replace `fr` with the language code being tested. Use a valid test audio URL for Baseaudio when playback behavior also needs to be checked.

Test more than the first screen:

- navigation and mobile navigation
- player and current-playback information
- Settings
- About PanPlay
- sharing and player-switching views
- laut.fm history, schedule, and station information
- Baseaudio file information and CPM information
- empty, loading, and error states
- desktop and narrow mobile layouts

Long translations often reveal clipping or wrapping problems that are invisible in English.

## Technical validation

Before submitting a translation:

1. Run PHP syntax validation on every changed file.
2. Compare its keys with the matching English file.
3. Confirm that all `%s` placeholders and intended HTML fragments remain intact.
4. Read the file strictly as UTF-8.
5. Confirm that the exact integrity line is present.
6. Search for likely mojibake such as `Ã`, `Â`, `â€`, `ï¿½`, or the Unicode replacement character.
7. Check that no NUL bytes or editor-generated backup files were added.
8. Open the language in PanPlay and inspect the relevant pages visually.

PHP syntax can be checked with:

```bash
php -l path/to/language-file.php
```

## JavaScript-visible text

Some legacy interface text is rendered by JavaScript. Translators still edit the PHP language files; they should not add translated strings directly to JavaScript files.

Developers maintaining Everlasting should add a language key first and then expose it through PanPlay's server-to-client i18n data. Shared strings use the core translation lookup, while extension strings use the active extension lookup. Hardcoded user-facing text in PHP templates or JavaScript should be avoided.

This PHP bridge describes the legacy architecture only. New PanPlay 1.0 code should follow the future JSON i18n contract once that contract has been finalized.

## Translation style

- Translate meaning, not individual words in isolation.
- Prefer natural interface language used by native speakers.
- Keep labels short enough for buttons, tabs, and mobile layouts.
- Use consistent terms for Player, Settings, Track history, Schedule, Station information, and Baseaudio.
- Do not translate `PanPlay`, `Pangom`, `laut.fm`, `Baseaudio`, `CPM`, or protocol/file-format names unless an established localized spelling exists.
- Do not make legal, privacy, or CPM text stronger or weaker than the English source.
- If the source is ambiguous, mention it in the pull request rather than guessing silently.

Machine translation can be a useful starting point, but every result should be reviewed in context. Chinese, Hindi, regional Spanish, and other languages with different grammar or layout behavior especially benefit from review by a fluent speaker.

## Submitting your work

1. Fork the [PanPlay repository](https://github.com/PangomNet/PanPlay).
2. Create a focused branch for the translation.
3. Commit only the Everlasting language files and any directly required registration change.
4. Open a pull request describing the language, code, translated scopes, and test coverage.
5. Mention whether the translation was reviewed by a native or fluent speaker.

Small corrections are welcome too. For a typo or wording problem, a focused pull request or a [GitHub issue](https://github.com/PangomNet/PanPlay/issues) with the language, screen, current wording, and suggested wording is enough.

## Pull request checklist

- [ ] I used the Everlasting English files as the structural reference.
- [ ] I translated values without renaming keys.
- [ ] I covered the core and all relevant extensions.
- [ ] I preserved placeholders, URLs, and required HTML.
- [ ] Every edited file is valid UTF-8.
- [ ] The integrity-check line is unchanged and readable.
- [ ] PHP syntax validation passes.
- [ ] I tested the language through the `hl` parameter.
- [ ] I checked desktop and mobile layouts.
- [ ] I documented any strings that still need review.

Thank you for helping PanPlay speak your language.

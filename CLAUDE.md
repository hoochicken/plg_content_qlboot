# plg_content_qlboot – notes for Claude

Content plugin: `{row}{span6}…{/span}{span6}…{/span}{/row}` in article text → Bootstrap 5 grid
(`<div class="qlboot row"><div class="col-12 col-md-6">…`) or flex (`type="flex"` → `flex6`).
User documentation: `README.md`.

## Structure

- Joomla 6 plugin: `services/provider.php`, namespace `Hoochicken\Plugin\Content\Qlboot`.
- `src/Extension/Qlboot.php`: event subscriber for `onContentPrepare` only. Renders, adds assets once per
  request, strips the tags for `com_finder.indexer` and the API client. Assets: own
  `plg_content_qlboot/qlboot.css` (flex styles), optional `bootstrap.css.grid` / `bootstrap.css` from
  Joomla, optional inline styles from the options (values whitelisted / cast to int).
- `src/Helper/Shortcode.php`: pure PHP, no Joomla dependency – parsing, paragraph unwrapping, HTML.
  All tag syntax lives here (`TAG` regex, attributes `type|class|id|style`, widths clamped to 1–12).
- `unwrapParagraphs()` is a small state machine: a `<p>` directly before tags is dropped together with
  its `</p>`, a paragraph with text before tags is closed in front of them, text after tags stays
  without `<p>` (it can contain block content such as `{loadposition}`). Other paragraphs are untouched.
  This must keep producing valid HTML – there are data-provider cases for every editor variant.
- `media/css/qlboot.css` → `media/plg_content_qlboot/css/`; language files without tag prefix
  (`language/<tag>/plg_content_qlboot(.sys).ini`), en-GB and de-DE must have the same keys.
- Legacy option values are still accepted: `default=row-fluid` means Bootstrap row, `bootstrap=1` means
  "grid only". The old `bootstrapVersion` option is ignored.

## Tests

```sh
docker.exe exec -e XDEBUG_MODE=off -w /var/www/html/plugins/content/qlboot webserver vendor/bin/phpunit
docker.exe exec -e XDEBUG_MODE=off -w /var/www/html/plugins/content/qlboot webserver vendor/bin/php-cs-fixer fix --dry-run --diff
```

- `tests/Unit/Helper/ShortcodeTest.php`: rendering, attributes, escaping, breakpoints, paragraph cases.
- `tests/Unit/Extension/QlbootTest.php`: event handling with a mocked app; `WebAssetManager` methods
  are magic, so the test mocks `__call` and records the calls.
- `tests/Unit/Package/PackageTest.php`: manifest ↔ files ↔ media, version = `_jupdate`, target platform
  matches Joomla 6, Bootstrap assets exist in the Joomla installation, language keys, PHP lint.

## Conventions

- PER-CS via `.php-cs-fixer.php`; PHP ≥ 8.3; Joomla 6 only (`_jupdate` targetplatform `6\..*`).
- Changing the output markup affects live articles: compare rendered pages before/after
  (fetch the articles that contain `{row` and diff the `.qlboot` blocks).

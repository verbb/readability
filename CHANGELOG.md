# Changelog

## 3.1.0 - 2026-12-11

### Deprecated
- Deprecated Readability in favour of [Forest](https://verbb.io/craft-plugins/forest), which is also free. Readability will remain available for Craft 5, but it won't be released for Craft 6. See [Other Plugins](https://verbb.io/craft-plugins/forest/docs/v1/get-started/other-plugins#readability) to compare the Readability and Forest syntax.

## 3.0.5 - 2026-10-05

### Fixed
- Fixed a low-severity denial-of-service vulnerability.
- Fixed numeric readability filters throwing errors for empty content.

## 3.0.4 - 2026-10-02

### Fixed
- Fixed a low-severity cross-site scripting vulnerability.

## 3.0.3 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.

## 3.0.2 - 2026-06-05

### Fixed
- Fix `textstatistics` dependency to avoid deprecated `create_function()` usage.

## 3.0.1 - 2025-07-18

### Changed
- Craft 5 compatibility.

## 3.0.0 - 2024-09-29

### Changed
- Now requires Craft 5.0+.

## 2.0.1 - 2025-07-18

### Changed
- Update English translations.

## 2.0.0 - 2024-09-29

> {note} The plugin’s package name has changed to `verbb/readability`. Readability will need be updated to 2.0 from a terminal, by running `composer require verbb/readability && composer remove mikestecker/craft-readability`.

### Changed
- Migration to `verbb/readability`.
- Now requires Craft 4.0+.

## 1.0.4 - 2018-04-04

### Changed
- Simply updated the base `craftcms/cms1` requirement from `^3.0.0-RC1` to `^3.0.0`.

## 1.0.3 - 2018-01-29

### Changed
- Updated path and repo name to fit within new recommended guidelines [as discussed here](https://craftcms.stackexchange.com/questions/23535/craft-3-plugin-backwards-compatibility-and-maintenance-for-2-x).

## 1.0.2 - 2017-12-11

### Changes
- Updated to require `craftcms/cms ^3.0.0-RC1`.
- Switched to `Craft::$app->view->registerTwigExtension` to register the Twig extension.

## 1.0.1 - 2017-11-07

### Changes
- Updated `composer.json`.

## 1.0.0 - 2017-11-06

### Added
- Initial release.

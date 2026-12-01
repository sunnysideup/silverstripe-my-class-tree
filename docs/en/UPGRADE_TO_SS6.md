# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: The module now requires `silverstripe/framework: ^6.0`. Support for `^4.0 || ^5.0` is dropped. Projects on SS4 or SS5 must stay on the previous release.

## Namespace and class changes

⚠️ BREAKING CHANGE: The controller namespace has been corrected, and the old one never matched the PSR-4 autoload mapping or the file path:

- Old: `Sunnysideup\MyClassTre\Controller\MyModel`
- New: `Sunnysideup\MyClassTree\Control\MyModel`

Required actions:

- Replace every reference to `Sunnysideup\MyClassTre\Controller\MyModel` in your code, config (YAML) and extensions with `Sunnysideup\MyClassTree\Control\MyModel`.
- Run `composer dump-autoload` and `?flush=all` after upgrading.

## Routing

The `admin-dev/mymodel//$Action/$ID` route in `_config/routes.yml` now points to the corrected class `Sunnysideup\MyClassTree\Control\MyModel`.

- If your project overrides or redefines this route, update the controller class there too. Otherwise the route will fail to load.

## Security and follow-up

🚨 **CRITICAL REVIEW REQUIRED: `Sunnysideup\MyClassTree\Control\MyModel` loads jQuery and jsTree from a CDN without SRI (Subresource Integrity) hashes. Add `integrity` and `crossorigin` attributes, or self-host the assets, before going to production.**

## Tooling

- `.editorconfig`: indentation for `yml`, `js`, `json`, `css` and `scss` files changed from 4 to 2 spaces. This only affects the formatting of those files.
- `.gitignore` added, ignoring `.agents/`.

## Notes

- The module has no templates or other SS5-specific code that needed changing.

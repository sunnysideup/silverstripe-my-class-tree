## Fixed
- `src/Control/MyModel.php`, `_config/routes.yml`: namespace `Sunnysideup\MyClassTre\Controller` changed to `Sunnysideup\MyClassTree\Control`, because it did not match the PSR-4 autoload mapping or the file path, so the class and route could not load.

## ⚠️ Upgrade work still to do
- `src/Control/MyModel.php`: the page loads jQuery and jsTree from a CDN with no SRI hashes. The module also has no templates or other SS5-specific code to change.

# Marketplace catalog submission

The Home Assistant Marketplace and HACS use the same catalog in `hacs/default`. Jetson Home is an `integration` repository. Users can install it as a custom repository before catalog inclusion through the link in the main README.

## Release checklist

1. Push the prepared changes to `grahamsz/jetson-home-assistant`. Confirm the **HACS validation**, **Hassfest validation**, and **Tests** GitHub Actions pass on the default branch. The HACS action must run without ignored checks.
2. Confirm the version in `custom_components/jetson_home/manifest.json`. Publish a full GitHub release from that commit with a matching tag, such as `v0.9.4` for version `0.9.4`. Include a summary of the changes in the release notes.
3. Fork `hacs/default` from its `master` branch. Add `"grahamsz/jetson-home-assistant"` in alphabetical order in the `integration` JSON list.
4. Open a pull request to `hacs/default` from the repository owner's personal GitHub account. Complete its current template and link the release plus successful HACS and hassfest runs. The owner or a major contributor must submit it.

The catalog review may take months. The README's custom-repository link works while the pull request waits. Before treating physical controls as production validated, complete the live checks in [VALIDATION.md](VALIDATION.md); the current automated tests do not exercise an installed Home Assistant instance or commissioned hardware.

The [catalog instructions](https://contributors.home-assistant.io/marketplace/guides/catalog/) are the source of truth if the submission process changes.

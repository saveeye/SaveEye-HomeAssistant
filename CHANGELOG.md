# Changelog

All notable changes to this project are documented here.

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.1.0] - 2026-12-09

### Added
- Ready for the Home Assistant Marketplace (Home Assistant 2026.11+): `categories` (`energy.meters_monitoring`) and `connectivity` (`mqtt`) in the manifest, so the integration shows up under Energy and the MQTT filter.
- hassfest validation workflow, required for the Marketplace catalog.

### Changed
- README install steps now cover the Marketplace, with a My Home Assistant install badge and a setup badge. GitHub-only install steps are hidden in the Marketplace.
- Removed unused `filename` and `render_readme` keys from `hacs.json`.

## [1.0.3] - 2026-10-20

### Fixed
- Extender cumulative energy consumption sensor now uses `total_increasing` instead of `measurement`, so it can be added to the Energy dashboard without a missing `last_reset` error (#2). Home Assistant may ask once to fix the statistics state class change under Developer Tools → Statistics.

## [1.0.2] - 2026-08-20

### Fixed
- Clamp `total_increasing` cumulative energy sensors so meter-reported rounding jitter no longer registers as a decrease, which was causing `recorder` to log "state is not strictly increasing" and corrupting Energy dashboard long-term statistics.

## [1.0.1] - 2026-03-16

### Added
- Support for multiple devices per config entry.

## [1.0.0] - 2026-03-16

### Added
- Initial release: MQTT-based SaveEye sensor integration with branding and HACS support.

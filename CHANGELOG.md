# Changelog

## [1.0.0] - 2026-11-27

First public release of the Hollow Knight PS4 GoldHEN cheat configuration for Title ID `CUSA13285`, game version `01.02`.

### Added
- GoldHEN JSON configuration with Inf HP and Max Geos entries retained from the existing cheat set.
- Infinite Jump runtime patch.
- True Invincibility runtime patch.
- Patch documentation with offsets and original/replacement bytes.
- Reverse-engineering notes describing the analysis workflow and known limitations.

### Tested
- Confirmed the configuration loads on PS4 with GoldHEN 2.4b18.12.
- Confirmed the tested saw and spike hazards no longer cause damage/death with True Invincibility enabled.
- Infinite Jump tested on the target game build.

### Compatibility
- Hollow Knight PS4, CUSA13285, version 01.02.
- Offsets are build-specific and are not guaranteed to work on other versions.

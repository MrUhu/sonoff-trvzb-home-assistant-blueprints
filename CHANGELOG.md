# Changelog

All notable changes to this project will be documented in this file.

## [In Progress]

### Changed
- Reorganized project structure: moved blueprints to `blueprints/` subdirectory
- Moved `sonoff-seasonal-pause.yaml` to `templates/` subdirectory as a template for a Home Assistant Boolean Helper Binary Sensor
- Added README.md documentation for each subdirectory (`blueprints/`, `templates/`)
- Restructured main README.md with project structure overview and quick links

## [v1.2] - 2026-04-28

**Contributors:** bentolor

### Fixed
- Fixed notifications due to vanished action. Fix based on [blueprint by kedinger](https://gist.github.com/dkedinger/6129ba612de18ed4d562cc2995a9dc5d)

## [v1.1] - 2026-04-14

**Contributors:** bentolor

### Added
- Added `sonoff_target_hvac_mode` configurable option to select if the thermostats should:
  - Follow the defined, static target temperature (`heat`)
  - Follow the internal weekly schedule (`auto`)
  - Keep it off (`off`)

# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Project Overview

Home Assistant blueprints and templates for Sonoff TRVZB thermostatic valves. Pure YAML configuration — no build system, no tests, no package manager.

## File Structure

- [`blueprints/`](blueprints/) — Home Assistant automation blueprints (YAML with `blueprint:` top-level key)
- [`templates/`](templates/) — Template entities for Home Assistant helpers (YAML with `template:` top-level key)

## YAML Conventions

- Blueprints use `blueprint:` key with `domain: automation`, `input:`, `triggers:`, `actions:` structure
- Templates use `template:` key with entity definitions (e.g., `binary_sensor:`)
- Jinja2 templating for state logic (see [`sonoff-seasonal-pause.yaml`](templates/sonoff-seasonal-pause.yaml))
- Use `{# comment #}` for Jinja2 comments, not `#` (which is YAML comment)
- Entity IDs referenced with `states('entity_id')` or `!input variable_name`
- Multiple entities handled via `multiple: true` in selectors and `for_each:` in repeat actions

## Testing

- No automated tests — validate by importing into Home Assistant Configuration → Blueprints → Import Blueprint
- Use Home Assistant Template Editor to test Jinja2 expressions before committing

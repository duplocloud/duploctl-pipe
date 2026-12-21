# Changelog  

Note: version releases in the 0.x.y range may introduce breaking changes.

## [Unreleased]

### Added

- Sends `X-Duplo-CI: bitbucket`, and an optional `WAF` variable (falling back to `DUPLO_WAF`) is sent as `X-Duplo-Waf` for the DuploCloud WAF ([DUPLO-45208](https://app.clickup.com/t/8655600/DUPLO-45208))

## [0.0.11] - 2026-03-18

## [0.0.10] - 2026-03-17

### Added

- `LOG_LEVEL` variable to control duploctl client log verbosity (DEBUG, INFO, WARN, ERROR), defaulting to WARN

### Fixed

- the variables were wrong and broke existing pipelines, these are fixed again
- updated import from deprecated `duplocloud.client.DuploClient` to `duplocloud.controller.DuploCtl`

## [0.0.9] - 2026-02-26

## [0.0.8] - 2026-02-26

### Fixed

- Reverted breaking variable rename: restored `HOST`, `TOKEN`, `TENANT` variable names (v0.0.7 incorrectly changed these to `DUPLO_HOST`, `DUPLO_TOKEN`, `DUPLO_TENANT`)

## [0.0.7] - 2026-02-25

### Added 

- tests to ensure quality
- better pipelines
- schema is driven by the pipe.yml
- many workflow updates and packages are made now

## 0.0.1  

minor: initial version


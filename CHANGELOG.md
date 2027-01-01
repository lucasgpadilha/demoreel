# Changelog

Versions follow [semantic versioning](https://semver.org). Before 1.0 a minor version may change behaviour; the
analysis schema and the API schemas only ever gain fields.

## 0.1.1 - unreleased

First version on PyPI: `uvx --python 3.13 demoreel serve` runs it without cloning the repository.

### Fixed

- An anti-cheat that runs outside a match (FACEIT's) keeps CS2 from starting, with HLAE and with the game's own
  recorder. Recording now stops at once and says to quit the anti-cheat, before the CS2 folder is touched, and
  HLAE is no longer taken for broken because of it.

### Changed

- The skill zip holds one `demoreel/` folder, the layout skill marketplaces expect.
- The source package names what goes into it, so files that exist on one machine only cannot be published.

### Documentation

- What six weeks of regular use look like, in the README.
- A play that makes CS2 itself fail: how to recognise it, and why changing the recorder does not help.

## 0.1.0 - 2026-11-26

First public version: demo analysis, highlight detection, first-person and 2D videos, brand kits, REST API, MCP
server, command line, web interface, and a skill for agents.

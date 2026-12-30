# Changelog

All notable changes to Orbit Saga SQL are recorded here.

## [Unreleased]

### Fixed

- Include the `py.typed` marker so downstream type checkers can consume the public package.
- Audit development dependencies in CI and set the pytest asyncio fixture scope explicitly.
- Document the supported Python range and provider-specific compatibility boundary.
- Clarify package installation prerequisites and keep local SQLite evidence separate from provider
  compatibility requirements.

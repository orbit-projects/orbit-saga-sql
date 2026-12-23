# Development and validation

The local adapter tests use `orbit-sql-sqlite` and a temporary database to verify table setup,
snapshot serialization, uniqueness, and stale-version rejection.

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
pip-audit --skip-editable --progress-spinner off
python -m build
```

Before release, run the same contract suite against PostgreSQL and MySQL, and validate the
checked-in migration with `orbit-migrations` in a disposable environment for each provider.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the `SQLSagaStore`, migration file, license, typing
marker, and provider-neutral Orbit SQL dependency metadata. Confirm clean installation on CPython
3.11–3.14 without importing database vendor SDKs.

Review persistence semantics against the Saga contract. Verify that reads use the documented
primary consistency path, `(definition, idempotency_key)` uniqueness spans revisions, updates use a
transaction and optimistic version comparison, and `list_incomplete()` returns a stable bounded
page without claiming exclusive ownership. Keep compare-and-swap in `save()` as the transition
guard when recovery workers overlap. Confirm JSON serialization bounds and sanitized errors that
omit SQL, payloads, and driver detail.

Treat the checked-in migration as a user-visible release artifact. Verify it through the documented
migration runner and compare fresh schema setup with migration-created schema. Review upgrade and
rollback expectations with each supported provider. Schema setup via `initialize_schema()` is for
development; production deployment uses a reviewed migration process. The adapter does not own the
database connection, encrypt stored Saga state, or prune records, so document those application and
operations responsibilities accurately.

Separate local SQLite evidence from provider CI or live database checks. A PostgreSQL or MySQL
release check should record database and driver versions, transaction/isolation behavior, concurrent
compare-and-swap races, uniqueness across revisions, migration application, and restart/recovery
cases. Do not infer either provider's compatibility from SQLite tests; retain the per-provider
compatibility status in release notes.

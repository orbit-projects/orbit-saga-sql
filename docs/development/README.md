# Development and provider validation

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

The local contract suite exercises SQLite through Orbit SQL. It does not establish PostgreSQL or
MySQL transaction behavior. Before using either service, run the same store contract against a
disposable database, including uniqueness across definition revisions, concurrent version updates,
migration application, and recovery after a process restart.

Use `initialize_schema()` for local development. Production deployments should apply the migration
through the reviewed deployment process. The store borrows its database connection, stores bounded
Saga state as JSON text, and does not encrypt or prune records. Set database permissions, backups,
retention, and access controls for the application's recovery requirements.

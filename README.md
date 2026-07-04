# vista-fm-browser

> ⚠️ **ARCHIVED 2026-07-04** (dormant since May 2026). Early PoC — the VEHU container role now lives in **vista-meta** (`make build/run`), the engine runtime in **m-test-engine** (`m engine`), and FileMan browsing consolidates in the VistA-Copilot navigator org. Read-only; no further development.

> Project folder is `vehu-docker-dev/` for historical reasons; the package and
> CLI are named `vista-fm-browser`.

A FileMan browser for inspecting and analysing all FileMan data in a VistA
server instance. Connects to the VEHU Docker container
(`yottadb/octo-vehu` — built nightly by YottaDB Inc.) running YottaDB.
Provides both a CLI and a Flask web UI for browsing the FileMan data
dictionary and record data, with JSON/CSV export. Entry point for VA VistA
data analysis.

## Two execution environments

| Environment | What runs | When |
|---|---|---|
| **Host** | unit tests only (uses `YdbFake`, no container) | `make test` |
| **VEHU container** | integration tests + live CLI / web UI | `pytest -m integration`, `fm-browser ...` |

The `yottadb` Python package is **not** available on the host — importing it
raises `ImportError`. That is expected, not a bug.

## Quickstart

```bash
make install                    # host-side: .venv, deps, pre-commit hooks
make test                       # host-side: unit tests (no container)

docker compose up -d            # start the VEHU container
docker compose exec vehu bash   # open a shell inside the container
source /etc/bashrc              # activate YDB + VEHU env

uv pip install -e '/opt/vista-fm-browser[dev,analysis]' -q
fm-browser files                # CLI smoke test
fm-browser serve                # web UI at http://localhost:5000
pytest tests/ -m integration    # integration tests
```

## YDB environment notes

`source /etc/bashrc` in the container performs all three required steps:

1. `ydb_env_set` — YDB library paths (`LD_LIBRARY_PATH`, `ydb_dist`)
2. `/home/vehu/etc/env` — VEHU database paths (`gtmgbldir`)
3. `export ydb_gbldir=/home/vehu/g/vehu.gld` — points the Python connector at VEHU data

**Never** use `source /usr/local/etc/ydb_env_set` alone — it points to an
empty database.

## Layout

```
src/vista_fm_browser/
    connection.py       # YdbConnection + host guard (raises ImportError on host)
    data_dictionary.py  # reads ^DD global — FileDef, FieldDef
    file_reader.py      # reads data globals — FileEntry
    exporter.py         # CSV / JSON export
    cli.py              # Click-based fm-browser CLI
    web/
        app.py          # Flask factory + routes
        templates/      # Jinja2 HTML templates

tests/
    conftest.py         # YdbFake, FAKE_DD, FAKE_PATIENT_GLOBAL fixtures

scripts/
    setup-container.sh  # idempotent container setup

docker-compose.yml
.devcontainer/
```

## Data paths

```
~/data/vista-fm-browser/input/    # downloaded VistA globals, raw exports
~/data/vista-fm-browser/output/   # exported CSV/JSON
~/data/vista-fm-browser/db/       # local SQLite cache (future)
```

## Develop

```bash
make test       # pytest (unit tests only — host safe)
make watch      # TDD mode
make check      # lint + mypy + coverage (CI gate)
```

See [`CLAUDE.md`](CLAUDE.md) for FileMan data dictionary reference, common
file numbers, datatype codes, and full dev workflow.

# Schema Versioner

A lightweight database schema versioning tool for managing and applying migrations across multiple database engines.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](#)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Supported Databases](#supported-databases)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Overview

**Schema Versioner** is a database-agnostic migration tool that helps you track, version, and apply schema changes to your databases in a controlled and reproducible way. Whether you're working on a small side project or a large-scale production system, Schema Versioner keeps your schema evolution organized, auditable, and reversible.

Each migration is an ordered, timestamped script. Schema Versioner records which migrations have been applied in a dedicated tracking table inside your database, so it always knows the current state of your schema and can bring a fresh database up to date or roll back unwanted changes.

## Features

- 🚀 **Database-agnostic** — a single CLI works across PostgreSQL, MySQL, SQLite, MariaDB, and more.
- 📜 **Ordered migrations** — migrations are applied in deterministic order using timestamp-based naming.
- ⏪ **Rollback support** — undo the most recent migration or roll back to a specific version.
- 🗃️ **State tracking** — a built-in tracking table records applied migrations so the tool is always in sync with your database.
- 🔌 **Pluggable drivers** — add support for new databases by implementing a simple driver interface.
- 🧪 **Dry-run mode** — preview the SQL that *would* be executed before committing any changes.
- 🔒 **Transactional migrations** — each migration runs inside a transaction when the database supports it.
- 📝 **Plain SQL or code-based migrations** — write migrations as `.sql` files or as Python scripts.
- 📦 **Zero external runtime dependencies** for the core engine.

## Installation

### Prerequisites

- Python 3.8 or newer
- `pip` (bundled with Python)
- A supported database engine (see [Supported Databases](#supported-databases))

### From PyPI (recommended)

```bash
pip install schema-versioner
```

### From source

Clone the repository and install in editable mode:

```bash
git clone https://github.com/DijieDeng/schema-versioner.git
cd schema-versioner
pip install -e .
```

### Verify the installation

```bash
schema-versioner --version
schema-versioner --help
```

## Usage

### 1. Initialize a project

Create a `migrations/` folder and the configuration file:

```bash
schema-versioner init
```

This generates:

```
migrations/
schema-versioner.toml
```

### 2. Create a new migration

```bash
schema-versioner create add_users_table
```

Generates a new migration file:

```
migrations/20260728_001_create_users_table.sql
```

Edit the file to include your `up` and `down` SQL:

```sql
-- migrate:up
CREATE TABLE users (
    id         SERIAL PRIMARY KEY,
    name       VARCHAR(255) NOT NULL,
    email      VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- migrate:down
DROP TABLE users;
```

### 3. Apply pending migrations

```bash
schema-versioner migrate
```

To preview changes without executing them, use the dry-run flag:

```bash
schema-versioner migrate --dry-run
```

### 4. Roll back migrations

Roll back the most recent migration:

```bash
schema-versioner rollback
```

Roll back to a specific version:

```bash
schema-versioner rollback --to 20260728_001
```

### 5. Check the current status

```bash
schema-versioner status
```

Sample output:

```
+-------------------------------+---------------------+----------+
| Migration                     | Applied At          | Status   |
+-------------------------------+---------------------+----------+
| 20260728_001_create_users_table | 2026-07-28 10:00:00 | applied  |
| 20260728_002_add_index          | —                   | pending  |
+-------------------------------+---------------------+----------+
```

## Supported Databases

Schema Versioner is designed to be database-agnostic. The following engines are currently supported:

| Database     | Status          | Driver / Adapter  |
|--------------|-----------------|-------------------|
| PostgreSQL   | ✅ Stable       | `psycopg2`        |
| MySQL        | ✅ Stable       | `mysql-connector`  |
| MariaDB      | ✅ Stable       | `mysql-connector`  |
| SQLite       | ✅ Stable       | built-in `sqlite3` |
| SQL Server   | 🧪 Experimental | `pyodbc`           |
| Oracle       | 🔜 Planned      | `cx_Oracle`        |

> Adding support for a new database is easy — implement the `DatabaseDriver` interface (see `src/schema_versioner/drivers/`) and register it in the driver factory.

## Configuration

Schema Versioner reads its settings from `schema-versioner.toml` in your project root. A minimal configuration looks like:

```toml
[database]
driver = "postgresql"     # postgresql | mysql | sqlite | ...
host = "localhost"
port = 5432
name = "my_app_db"
user = "db_user"
password = "env:DB_PASSWORD"   # 'env:' prefix reads from an environment variable

[migrations]
directory = "migrations"
table = "schema_migrations"   # name of the tracking table
```

Environment variables can be referenced with the `env:` prefix to keep secrets out of version control.

## Project Structure

```
schema-versioner/
├── src/                # Source code for the tool
├── tests/              # Unit and integration tests
├── docs/               # Documentation and guides
├── migrations/         # Example migrations (created by `init`)
├── schema-versioner.toml
├── README.md
└── LICENSE
```

## Contributing

Contributions are welcome and greatly appreciated! This project follows a standard fork-and-pull-request workflow.

### Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:

   ```bash
   git clone https://github.com/<your-username>/schema-versioner.git
   cd schema-versioner
   ```

3. **Create a branch** for your work. External contributors should base their work on the `community-contributions` branch:

   ```bash
   git checkout community-contributions
   git checkout -b feature/my-awesome-feature
   ```

4. **Install** the project in editable mode with test dependencies:

   ```bash
   pip install -e ".[dev]"
   ```

5. **Make your changes** and add tests for any new functionality.

6. **Run the test suite** to make sure everything passes:

   ```bash
   pytest
   ```

   Lint and format your code:

   ```bash
   flake8 src tests
   black src tests
   ```

7. **Commit** your changes using clear, descriptive commit messages:

   ```bash
   git commit -m "Add support for Oracle database driver"
   ```

8. **Push** to your fork and open a pull request **targeting the `community-contributions` branch**:

   ```bash
   git push origin feature/my-awesome-feature
   ```

### Pull Request Guidelines

- Keep pull requests focused — one feature or fix per PR.
- Include a clear description of **what** changed and **why**.
- Add or update tests covering your changes.
- Ensure the full test suite passes before requesting review.
- Update documentation (`docs/`) when your change affects user-facing behavior.
- Follow the existing code style (enforced via `black` and `flake8`).

### Reporting Issues

- Use [GitHub Issues](https://github.com/DijieDeng/schema-versioner/issues) to report bugs or request features.
- Include steps to reproduce, expected vs. actual behavior, and your environment details (OS, Python version, database engine).

### Code of Conduct

Be respectful and constructive. Harassment or discriminatory behavior will not be tolerated.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

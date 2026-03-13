# Architecture Overview

## Project Structure

```
urn-randomization-flask/
├── urand/                    # Core randomization engine (no Flask dependency)
│   ├── study.py             # Study class — randomization logic
│   ├── db.py                # Database schema, table creation, config storage
│   ├── config.py            # YAML config loading, plugin initialization
│   ├── cli.py               # Click CLI commands (urn randomize, export, etc.)
│   └── config_default.yaml  # Default parameter values
│
├── urand_gui/               # Flask web application
│   ├── __init__.py          # App factory, lazy Study proxy, demo mode
│   ├── app.py               # Route handlers (web UI + REST API)
│   ├── models.py            # User, Study, OAuth SQLAlchemy models
│   ├── forms.py             # WTForms (derived from dynamic participant model)
│   ├── oauth.py             # Google OAuth 2.0 via Flask-Dance
│   ├── plots.py             # Bokeh chart generation
│   ├── cli.py               # Flask CLI commands (createdb, add_user, etc.)
│   ├── config.py            # Flask configuration from env vars
│   ├── templates/           # Jinja2 HTML templates
│   └── static/              # CSS, JS, logos, favicons
│
├── plugins/                  # Custom randomization plugins
│   └── tues_asgmt.py       # Example: Tuesday assignment cap
│
├── tests/                    # Test suite
├── sphinx-config/            # Sphinx documentation source
├── config.yaml               # Study configuration (git-ignored)
├── config-sample.yaml        # Configuration template
└── config-demo.yaml          # Demo study configuration
```

## Separation of Concerns

The codebase is split into two independent layers:

### `urand` — Core Engine
- Pure Python, no web framework dependency
- Handles: randomization algorithm, database operations, configuration, CLI
- Can be used standalone via the `urn` CLI or imported as a library
- Depends on: NumPy, Pandas, SciPy, SQLAlchemy, confuse, pluginbase

### `urand_gui` — Web Interface
- Flask application that wraps the core engine
- Handles: web UI, REST API, authentication, visualization
- Depends on: Flask, Flask-Login, Flask-Dance, Bokeh, bootstrap-flask

This separation means you can use the randomization engine without the web interface (e.g., in a Jupyter notebook or a batch script).

## Data Flow

```
                    ┌─────────────┐
                    │  Web Browser │
                    └──────┬──────┘
                           │ HTTP
                    ┌──────▼──────┐
                    │  Flask App  │──── Google OAuth
                    │  (urand_gui)│
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │     Study Instance      │
              │       (urand)           │
              ├─────────────────────────┤
              │ 1. Load config (YAML)   │
              │ 2. Build urns           │
              │ 3. Calculate imbalance  │
              │ 4. Draw from urn        │
              │ 5. Run plugins          │
              │ 6. Save to DB           │
              └────────────┬────────────┘
                           │
              ┌────────────▼────────────┐
              │    SQLite Database      │
              ├─────────────────────────┤
              │ {study_name}_config     │
              │ {study_name}_history    │
              │ user                    │
              │ flask_dance_oauth       │
              └─────────────────────────┘
```

## Key Design Decisions

### Dynamic Table Schema
The participant table schema is programmatically defined from the study configuration — each factor becomes an `Enum` column (`f_site`, `f_age_group`, etc.) with its levels as valid values. After the schema is created, SQLAlchemy's `automap_base()` generates ORM classes from the defined metadata.

**Why?** Different studies have different factors. A static schema would require code changes for each new study.

### Lazy Study Initialization
The `Study` object is wrapped in a `_LazyStudy` proxy that defers initialization until first attribute access. This prevents import-time errors when the config file or database isn't available (e.g., during Sphinx doc builds or CI).

### RNG State Persistence
After each randomization, the full NumPy PCG64 state is serialized and stored in the `bg_state` column. This creates an auditable chain — each assignment's randomness can be traced back to the seed.

### Plugin Post-Processing
Plugins run _after_ the initial urn draw, receiving the tentative assignment. They can modify the treatment (e.g., enforce daily caps) before it's committed to the database. This keeps the core algorithm clean while allowing study-specific business rules.

### Dual Authentication
- **Web UI**: Google OAuth 2.0 via Flask-Dance (session cookies)
- **REST API**: API keys passed as query parameters

Both methods resolve to the same `User` model, so the authorization logic is shared.

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Randomization | NumPy PCG64, SciPy |
| Data handling | Pandas, SQLAlchemy |
| Configuration | confuse (YAML) |
| Web framework | Flask |
| Authentication | Flask-Dance (OAuth), Flask-Login |
| Forms | WTForms, WTForms-Alchemy |
| Visualization | Bokeh |
| Frontend | Bootstrap 4, DataTables.js |
| Plugins | pluginbase |
| Database | SQLite (default), any SQLAlchemy-supported DB |

# Database Schema

The system uses two separate SQLite databases (or one shared database with multiple tables):

1. **Study database** — randomization data (managed by `urand`)
2. **Flask database** — users and OAuth tokens (managed by `urand_gui`)

## Study Tables

For each study, two tables are created with the study name as a prefix. Non-word characters (spaces, hyphens, etc.) in the study name are replaced with underscores in the table name (e.g., "Example Study" → `Example_Study_config`).

### `{study_name}_config`

Stores study parameters as key-value pairs.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `param` | VARCHAR | PRIMARY KEY | Parameter name |
| `value` | VARCHAR | | Parameter value (may be JSON for complex types) |

**Rows stored:**

| param | value (example) |
|-------|----------------|
| `w` | `1` |
| `alpha` | `0` |
| `beta` | `1` |
| `D` | `chisquare` |
| `urn_selection` | `method1` |
| `treatments` | `["Treatment A", "Treatment B", "Placebo"]` |
| `factors` | `{"sex": ["Male", "Female"], "age_group": ["18-40", "41-65", "65+"]}` |
| `starting_seed` | `100` |
| `target_enrollment` | `200` |

### `{study_name}_history`

Records all participant assignments. The column set is **dynamic** — factor columns are generated from the study configuration.

**Fixed columns:**

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | VARCHAR | PRIMARY KEY, UNIQUE | Participant identifier |
| `trt` | ENUM | NOT NULL | Assigned treatment arm |
| `datetime` | DATETIME | NOT NULL | Assignment timestamp (UTC) |
| `user` | VARCHAR | NOT NULL | Username who performed the randomization |
| `bg_state` | JSON | NULLABLE | NumPy PCG64 RNG state after this assignment |

**Dynamic factor columns** (one per factor, prefixed with `f_`):

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `f_{factor_name}` | ENUM | NOT NULL | Participant's level for this factor |

**Example** for a study with factors `sex` and `age_group` and treatments `[Drug A, Drug B, Placebo]`:

| id | f_sex | f_age_group | trt | datetime | user | bg_state |
|----|-------|-------------|-----|----------|------|----------|
| P001 | Male | 18-40 | Drug A | 2025-09-01 09:00:00 | admin | `{...}` |
| P002 | Female | 65+ | Placebo | 2025-09-08 09:00:00 | admin | `{...}` |

The `ENUM` types are generated from the configuration:
- `f_sex`: `ENUM('Male', 'Female')`
- `f_age_group`: `ENUM('18-40', '41-65', '65+')`
- `trt`: `ENUM('Drug A', 'Drug B', 'Placebo')`

## Flask Tables

### `user`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTO | Internal user ID |
| `username` | VARCHAR | UNIQUE, NOT NULL | Display name |
| `email` | VARCHAR | UNIQUE | Email address (used for OAuth matching) |
| `api_key` | VARCHAR | | API key for REST access (hex token) |

### `study`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTO | Internal study ID |
| `name` | VARCHAR | UNIQUE | Study name (matches config YAML key) |

### `user_to_study`

Many-to-many association between users and studies.

| Column | Type | Constraints |
|--------|------|-------------|
| `user_id` | INTEGER | PK, FK → user.id |
| `study_id` | INTEGER | PK, FK → study.id |

### `flask_dance_oauth`

Stores OAuth tokens (managed by Flask-Dance).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY | |
| `provider` | VARCHAR | NOT NULL | OAuth provider (e.g., `google`) |
| `provider_user_id` | VARCHAR | UNIQUE, NOT NULL | Google user ID |
| `token` | JSON | | OAuth token (stored as JSON) |
| `user_id` | INTEGER | NOT NULL, FK → user.id | Linked user |

## How Tables are Created

### Study tables (`urand/db.py`)

Study tables are created dynamically when `Study()` is instantiated:

1. Read the config YAML for treatments and factors
2. Define columns: `id`, `f_{factor}` (as Enum), `trt` (as Enum), `datetime`, `user`, `bg_state`
3. Call `Table(study_name + "_history", metadata, *columns)` and `metadata.create_all()`
4. Populate the config table with parameter key-value pairs

### Flask tables (`urand_gui/models.py`)

Flask tables use standard SQLAlchemy declarative models and are created with `flask createdb` (which calls `db.create_all()`).

## Accessing the Database

### From Python

```python
from urand.study import Study

study = Study("My Study")

# Get all participants as a DataFrame
df = study.export_history()

# Get a specific participant
p = study.get_participant("P001")

# Direct SQLAlchemy access
session = study.session
rows = session.query(study.participant).all()
```

### From SQLite CLI

```bash
sqlite3 urn-randomization.db

.tables
# Example_Study_config  Example_Study_history  user  study  ...

SELECT * FROM "Example_Study_history" LIMIT 5;
SELECT value FROM "Example_Study_config" WHERE param = 'treatments';
```

## The `bg_state` Column

The `bg_state` column stores the serialized NumPy PCG64 random number generator state as JSON. This is critical for reproducibility:

```json
{
  "bit_generator": "PCG64",
  "state": {
    "state": 123456789,
    "inc": 987654321
  },
  "has_uint32": 0,
  "uinteger": 0
}
```

Each participant's `bg_state` is the RNG state **after** their assignment. To reproduce the sequence, load the previous participant's `bg_state` and run the algorithm — it will produce the same treatment assignment.

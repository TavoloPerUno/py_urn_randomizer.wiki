# Writing a Plugin

The plugin system lets you add custom post-processing logic that runs after each randomization. Plugins can modify the treatment assignment before it's saved to the database.

## How Plugins Work

1. Place a `.py` file in the `plugins/` directory.
2. The file must define a `randomize(study, participant)` function.
3. After the urn draws a treatment, every plugin's `randomize()` function is called in sequence.
4. The plugin can inspect the assignment and modify `participant.trt` if needed.
5. The final `participant` object is then saved to the database.

## Plugin Interface

```python
# plugins/my_plugin.py

service = "my_plugin"  # Optional: set as participant.user when the plugin overrides

def randomize(study, participant):
    """
    Post-processing hook called after urn randomization.

    Args:
        study: urand.study.Study instance. Provides access to:
            - study.study_name: str
            - study.treatments: list of treatment names
            - study.factors: dict of factor names to levels
            - study.export_history(): DataFrame of all assignments
            - study.get_participant(id): DataFrame for specific participant
            - study.session: SQLAlchemy session

        participant: SQLAlchemy row object with attributes:
            - participant.id: str
            - participant.trt: str (current assignment — can be modified)
            - participant.user: str
            - participant.datetime: datetime
            - participant.f_{factor_name}: str (for each factor)

    Returns:
        participant: The (possibly modified) participant object.
    """
    # Your logic here
    return participant
```

## Example: Daily Cap

Limit a specific treatment arm to at most 3 assignments per day:

```python
# plugins/daily_cap.py

from datetime import datetime, timezone

service = "daily_cap"

MAX_PER_DAY = 3
CAPPED_TREATMENT = "Treatment A"
FALLBACK_TREATMENT = "Treatment B"

def randomize(study, participant):
    if participant.trt != CAPPED_TREATMENT:
        return participant

    today = datetime.now(timezone.utc).date()
    history = study.export_history()

    if len(history) == 0:
        return participant

    # Count today's assignments to the capped treatment
    history["date"] = history["datetime"].dt.date
    today_count = len(
        history[(history["date"] == today) & (history["trt"] == CAPPED_TREATMENT)]
    )

    if today_count >= MAX_PER_DAY:
        participant.trt = FALLBACK_TREATMENT
        participant.user = f"{participant.user} (capped by {service})"

    return participant
```

## Example: Site-Specific Override

Force all participants from a specific site to receive the same treatment:

```python
# plugins/site_override.py

service = "site_override"

def randomize(study, participant):
    if study.study_name != "My Trial":
        return participant

    if getattr(participant, "f_site", None) == "Site 3":
        participant.trt = "Treatment B"

    return participant
```

## Example: Logging

A plugin that doesn't modify assignments but logs them:

```python
# plugins/audit_log.py

import logging

logger = logging.getLogger("audit")
service = "audit_log"

def randomize(study, participant):
    logger.info(
        "Randomized %s → %s (factors: %s)",
        participant.id,
        participant.trt,
        {c.name: getattr(participant, c.name)
         for c in participant.__table__.columns
         if c.name.startswith("f_")},
    )
    return participant
```

## Plugin Execution Order

Plugins are loaded from the `plugins/` directory in the order returned by `list_plugins()` (alphabetical by filename). If execution order matters, prefix filenames with numbers:

```
plugins/
├── 01_validate.py
├── 02_daily_cap.py
└── 03_audit_log.py
```

## Disabling a Plugin

To disable a plugin without deleting it, rename the file to not end in `.py`:

```bash
mv plugins/daily_cap.py plugins/daily_cap.py.disabled
```

## Testing a Plugin

You can test a plugin in isolation by creating a mock study and participant:

```python
from plugins.my_plugin import randomize

class MockParticipant:
    def __init__(self):
        self.id = "TEST001"
        self.trt = "Treatment A"
        self.user = "test"
        self.f_site = "Site 1"

class MockStudy:
    study_name = "My Trial"
    treatments = ["Treatment A", "Treatment B"]

result = randomize(MockStudy(), MockParticipant())
print(f"Assignment: {result.trt}")
```

## Important Notes

- Plugins run **after** the urn draw. The initial assignment reflects the urn's probabilities. Plugin overrides bypass the adaptive mechanism, so use them sparingly.
- If a plugin modifies `participant.trt`, the urn state has already been updated based on the original draw. This means the urn "remembers" the original assignment, not the override.
- Keep plugins simple and focused. Complex logic is better handled in the core study configuration.

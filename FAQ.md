# FAQ

## General

### What is urn randomization?
Urn randomization (Wei, 1978) is an adaptive randomization method for clinical trials. It uses a virtual "urn" of colored balls to assign treatments, adjusting probabilities after each assignment to maintain balance across prognostic factors. See [[How Urn Randomization Works]] for a detailed explanation.

### How does this compare to randomization in platforms like REDCap?
REDCap's built-in randomization module supports stratified permuted block randomization using pre-generated allocation tables (minimization is available via a separate [external module](https://github.com/Nottingham-CTU/REDCap-Minimization)). This system uses urn randomization (Wei, 1978), which differs in that:
- It does not require pre-generated allocation tables — assignments are computed adaptively in real time
- It has lower allocation predictability than permuted block designs (Wei & Lachin, 1988)
- It handles many prognostic factors without the combinatorial explosion that limits stratified block designs (Kalish & Begg, 1985)

Both approaches are valid. The choice depends on your trial's needs — see [[Comparison with Other Methods]] for details.

### Can I use this for a multi-site trial?
Yes. Add `site` as a factor in your configuration. Each site combination gets its own urn, so balance is maintained within and across sites.

### Is the randomization reproducible?
Yes. The system uses NumPy's PCG64 pseudo-random number generator with a configurable seed. The full RNG state is saved after each assignment. Given the same seed and sequence of participants, the system produces identical assignments.

### How many treatment arms can I have?
There is no hard limit. The system supports any number of treatment arms. The urn mechanism generalizes naturally — each arm gets its own set of balls.

### How many factors can I have?
Practically, 8–10 factors work well. The system handles many factors better than stratified randomization because it uses per-factor urns rather than per-stratum blocks. However, with very many factors, the imbalance correction becomes diluted.

## Setup & Configuration

### What Python version do I need?
Python 3.12 or later.

### Can I use PostgreSQL instead of SQLite?
Yes. Change the `db` parameter in `config.yaml` to any SQLAlchemy-compatible connection string:
```yaml
db: postgresql://user:password@localhost/urn_randomization
```

### Can I change the urn parameters mid-study?
Changing `alpha`, `beta`, or `w` mid-study is technically possible (edit the config table in the database), but it alters the adaptive behavior going forward. The existing assignments remain unchanged. Document any parameter changes carefully for your audit trail.

### How do I add a new factor level to an existing study?
You cannot add new factor levels after the database tables are created, because the columns use SQL `ENUM` types. To add levels:
1. Export your data: `urn -s "Study" export backup.csv`
2. Update the config YAML with the new levels
3. Delete the old tables (or use a new database)
4. Re-initialize: `flask createdb`
5. Re-import: `urn -s "Study" upload_participants backup.csv`

### What does `target_enrollment` do?
It enables the enrollment progress bar in the web dashboard. It's purely informational — it doesn't stop randomization when the target is reached.

## Web Interface

### Why do I see "User not found" after Google login?
Users must be pre-registered before they can log in. Ask an administrator to run:
```bash
flask add_user yourname your-google-email@gmail.com
```

### Can I use a different OAuth provider (GitHub, Microsoft)?
The current implementation uses Google OAuth via Flask-Dance. Supporting other providers would require modifying `urand_gui/oauth.py` to add a new blueprint. Flask-Dance supports many providers out of the box.

### How do I export the participant table?
Click the Excel icon above the participant table in the dashboard. This exports all participants (not just the current page) to an `.xlsx` file.

### Can multiple users randomize simultaneously?
Yes. Each randomization is an atomic database operation. The RNG state is loaded and saved within a single transaction, so concurrent users won't produce conflicts. However, with SQLite, write contention under very high concurrency may be a concern — consider PostgreSQL for busy deployments.

## REST API

### How do I get my API key?
Your API key is generated when an administrator runs `flask add_user`. Ask them for it, or query the database directly:
```bash
flask list_users
```

### Can I regenerate a lost API key?
There's no built-in command for this. You can update it directly:
```python
from urand_gui.models import User, db
user = User.query.filter_by(email="your@email.com").first()
user.api_key = secrets.token_hex(32)
db.session.commit()
```

### Is the API rate-limited?
No built-in rate limiting. For production deployments, consider adding rate limiting at the reverse proxy level (Nginx, Cloudflare, etc.).

## Deployment

### Can I deploy to AWS/GCP/Azure instead of Render?
Yes. The app is a standard Flask WSGI application. Deploy it anywhere that supports Python:
- **AWS**: Elastic Beanstalk, ECS, or Lambda (with Zappa)
- **GCP**: App Engine or Cloud Run
- **Azure**: App Service
- **Self-hosted**: Gunicorn behind Nginx

### How do I back up my data?
For SQLite, copy the `.db` file:
```bash
cp urn-randomization.db urn-randomization-backup-$(date +%Y%m%d).db
```
For PostgreSQL, use `pg_dump`.

### What's demo mode?
Setting `DEMO_MODE=true` bypasses OAuth and auto-logs in all visitors as a demo user. It's meant for public demonstrations — never use it with real clinical data.

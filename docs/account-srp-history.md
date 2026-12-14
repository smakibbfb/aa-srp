# Account SRP history

This fork is based on upstream AA-SRP 5.14.2 and identifies itself as
`5.14.2+corp.1`. It preserves the account search, linked-character history and
the fix that sums all approved requests on the account detail page.

## Updating the Docker installation

Requirements: Python 3.12–3.14, Alliance Auth >=5.5,<6 and
`django-eveonline-sde>=2`. Take a database backup before applying upstream's
new database migrations.

Replace the existing `aa-srp` requirement with the Git URL for this fork and
pin its published commit. Remove the old, additional Dockerfile line that
force-installs commit `2f4bab4d3821fe6d818ee427c36b981090a1b9d2` (or any older
SRP commit); otherwise it will override the requirements file again.

Keep the normal `RUN pip install -r requirements.txt` installation step.
Rebuild and start the containers, then apply migrations and collect static files:

```sh
docker compose build --no-cache
docker compose --env-file=.env up -d --force-recreate
docker compose exec allianceauth_gunicorn auth migrate
docker compose exec allianceauth_gunicorn auth collectstatic --noinput
```

Confirm the installed package version and Git revision:

```sh
docker compose exec allianceauth_gunicorn python -c "import importlib.metadata as m; d=m.distribution('aa-srp'); print(d.version); print(d.read_text('direct_url.json'))"
```

The version should be `5.14.2+corp.1`. Check account totals and submit a test
claim after installation. Upstream now also accepts in-game external ESI
killmail links when a loss is not yet available from zKillboard.

## Reporting

SRP staff can use **Account SRP history** in the navigation to search by main,
any currently linked alt, or Auth username. Select a result to see the account's
currently linked characters, corporation names, lifetime approved SRP total,
and all submitted requests with dates, ships, fleets, statuses and amounts.
Search results show 25 accounts per page; history shows 50 requests per page.

An account means one Alliance Auth user and all their linked characters.
Totals combine requests across every fleet, including closed and completed
fleets. Only approved requests contribute to the total; pending and rejected
requests remain visible in the history. AA-SRP has no payment confirmation
status, so approved ISK must not be interpreted as confirmed paid ISK.

Access requires `aasrp.basic_access` and either `aasrp.manage_srp` or
`aasrp.manage_srp_requests`, including when visiting an account URL directly.
No new permissions, database fields, migrations or ESI scopes are required.

Historical requests belong to their recorded creator, not a character's current
owner. Transferring an alt does not transfer its old claims. Search and the
linked character list reflect current Auth ownership. Requests attributed to
the existing deleted-user sentinel cannot be separated back into the original
deleted accounts. This page reports SRP and linked character identities; it
does not expose unrelated account data or authentication tokens.

## Validation

For the 5.14.2 update, 89 tests passed across account reporting, general views
(including claim submission) and the SRP manager/killmail parsing. These ran
with Python 3.12, Django 5.2, Alliance Auth 5.7.1 and SDE 2.0.0, using SQLite
and in-memory cache services locally. Production MySQL/Redis and the complete
installed app stack still need verification during deployment.

Regression tests are in `aasrp/tests/test_views_accounts.py`, covering access,
main/alt/username search, approved totals, ownership transfer, empty results
and missing accounts. Run in the usual Alliance Auth test environment:

```sh
DJANGO_SETTINGS_MODULE=testauth.settings.local python runtests.py aasrp.tests.test_views_accounts -v 2
```

Before production installation, run these tests and the repository's usual
CI checks, then check the page on a staging Auth installation with real data.

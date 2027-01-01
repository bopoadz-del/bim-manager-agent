# BIM Manager agent

A service (package name `mep-judge`) that reads an IFC model, finds MEP clashes and clearance violations, proposes moves, checks each move with three monitors and gives a reviewer a change set. **This repository was replaced on 24 December 2026 by [epc-mep-monorepo](https://github.com/bopoadz-del/epc-mep-monorepo), where the service lives in `packages/bim-manager-agent`. It is no longer worked on here.**

## Status

**Replaced.** Checked on 1 January 2027 at commit `97c3e7a`.

- **Last commit**: 7 September 2026 (UTC), public clearance rules and the conditions for using them.
- **CI**: the last run on `main` (7 September 2026) passed.
- **Deployment**: `render.yaml` describes a Render deployment, but this repository names no live address.
- Fixes made after the move are only in the successor.

Known faults and limits of this version (the successor fixes the first three):

- Moves accepted in the same zone are not checked against each other, so applying all of them can create a new clash.
- The change set and the BCF comments label a clash that no move solved as `full`, which means fully verified. Read the entry's `status` too.
- A move that a reviewer rejects or edits stays on its zone's branch.
- An engineer has to check the output before anyone uses it.
- The clearance figures in `app/rules/public_seed_rules.json` are marked as unverified. No clearance rule has fired on a real building model (`artifacts/mep-judge/ACCEPTANCE.md`, "What is not proven").
- An upload runs inside the request. A worker process exists, but the API gives it no jobs.

The uploaded IFC file is never changed. Proposals are vectors that an engineer applies in the authoring tool.

## Install, run and test

With Docker, from the repository root:

```bash
cp .env.example .env                 # set your own MEPJ_BOOTSTRAP_API_KEY
docker compose up --build            # API on port 8000, worker, PostgreSQL, Redis
curl -s localhost:8000/health
```

Without Docker (Python 3.12):

```bash
pip install -e ".[dev]"
mkdir -p var
export MEPJ_DATABASE_URL="sqlite+pysqlite:///./var/mepj.db"
alembic upgrade head
uvicorn app.main:app --port 8000
```

The review page is at `/ui/`. The API is described in `openapi.json`. It has not been reviewed for public exposure.

```bash
bash scripts/fetch_fixtures.sh       # optional: downloads a 47 MB public model for one acceptance test
pytest tests -q                      # add -m "not slow" to leave that test out
python scripts/vendor_kit.py --check # the clash kit in vendor/ matches VENDOR.lock
```

## Licence

There is no licence file in this repository.

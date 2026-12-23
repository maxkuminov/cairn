# Cairn

A self-hosted file-integrity monitor and OpenTimestamps notary with a web panel. It watches file sets ("collections") for
deletion, modification and corruption, and anchors file hashes to Bitcoin. Python (the `Dockerfile` sets the version), FastAPI, SQLAlchemy async,
SQLite (WAL), Jinja2 + htmx, the `ots` CLI.

**Cairn's product is a trust claim.** The expensive failure is a **false negative**: a changed or deleted file that scans
clean, an alert that is never sent, or a proof that verifies when it shouldn't. Say this when you brief a reviewer.

Requirements are in `openspec/specs/` (**the spec wins** over every other document), the reasons in `DESIGN.md`, the
history of each change in `openspec/changes/archive/`.

## Hard limits

- **Cairn never modifies or deletes a watched file.** Watched folders are mounted read-only; the database and the proof
  store are the only writable volumes. Cairn doesn't restore files either: recovery is instructions only.
- **A stamp never destroys an existing proof**, and nothing but the healing sweep moves a proof to another file's path.
- **Never run a scan, an accept or a stamp against production data to test something.** Use a local copy (below).
- **Only one pod may run:** one replica, strategy `Recreate`. CLI commands in that pod are a second process; the run claims
  and the proof lock keep the two apart.
- **Never run `cairn accept` on the live database unless Max asks for exactly that.** It shows nothing first, accepts every
  change and deletion, and without `--collection` does so for all collections.
- **Migrations run by themselves when the container starts** (`CAIRN_AUTO_MIGRATE=1`), so merging a migration applies it
  to the live database.
- **The repo is public.** Never put host paths, secrets or personal data in a tracked file, a commit message, an issue or a
  PR.
- **Don't use the Compose targets for the homelab** (`make deploy`, `up`, `restart`): it runs on k3s. They are for other
  people's Compose hosts.

## Workflow

The standard flow is in `~/.claude/rules/engineering-workflow.md`. Specific to this repo:

- Changes go through OpenSpec. **The adversarial review is mandatory** for anything touching hashing, the scan → diff →
  classify path, stamping, upgrading, verifying or exporting proofs.
- Work on a branch, open a PR that closes the coordination issue, wait for CI (`test` and `build-scan`), squash-merge.
  **Max has given standing authorization for this, up to and including the merge and watching the rollout: don't ask per
  change.** Stage only the files of your change. This covers the merge, not
  the review gates, which still come first. A PR that touches only documents or OpenSpec gets no checks, so there is
  nothing to wait for.
- **A new Python version or a new `opentimestamps` version needs a real `ots` stamp, upgrade and verify first.** That stack
  is barely maintained, and CI skips the live calendar tests. Don't merge such a Renovate PR on green CI alone.
- **Merging deploys** when it touches an image input: `src/`, `alembic/`, `alembic.ini`, `Dockerfile`, `.dockerignore`,
  `.trivyignore`, `requirements.txt`, `pyproject.toml`, `README.md` or `image.yml`. The `image` workflow publishes
  `main-<sha>-<run>` and Flux rolls it out. Other docs and OpenSpec changes don't restart anything. A README-only PR
  gets no checks but does deploy (the tests run before the image is published).
- A rollout interrupts a running scan (recorded `interrupted`, run again on its next cadence). Before merging, check
  `runs` for a long deep pass in progress if that matters.
- After the merge, watch the `image` workflow, then check that `kubectl -n cairn get deploy cairn -o
  jsonpath='{..image}'` shows the new tag, `kubectl -n cairn rollout status deploy/cairn` succeeds and the public
  `/healthz` reads `ok`.

## Checks

- `.venv/bin/python -m pytest -q` takes about 14 minutes. CI runs it on every PR that touches code, tests or
  dependencies.
- `make audit` checks dependencies.

**Looking at the panel** (UI review and the `user-representative` pass). The live panel is behind single sign-on and
shows production data, so use a local copy:

1. Take an online backup of the production database (`sqlite3 -readonly … ".backup …"`).
2. **Strip the alert settings from the copy**: the `smtp_*` rows of `app_settings` and every `collections.alert_json`.
   Otherwise the copy can send real mail.
3. Serve it with `CAIRN_DATABASE_URL=sqlite+aiosqlite:////<copy>.db CAIRN_PROOF_STORE_PATH=<empty dir>
   CAIRN_SCHEDULER_ENABLED=0 CAIRN_AUTO_MIGRATE=0 uvicorn src.main:app`, with no `CAIRN_SMTP_*` set. If your branch has a
   migration, migrate the copy first.
4. Never start a scan there: the roots are container paths that don't exist on this machine.

Tell the reviewer that Cairn is a tool for a technical operator, not a consumer app.

## Looks wrong, is deliberate

- SQLite, not Postgres: a safety tool must run without a database service.
- **Single mode has no login.** The homelab puts single sign-on in front of the panel, and `/healthz` stays public for
  monitoring. `CAIRN_AUTH_MODE=multi` has no login page yet, so don't remove the sign-on.
- The SMTP password can be stored in the database, so that mail can be set up from the panel.
- Verification uses a block explorer by default. The `ots` CLI can only verify against a Bitcoin node.
- "Corpus" survives in the spec id `corpus-management`, some constraint names, the CLI aliases (`add-corpus`, `--corpus`)
  and the old URLs, which redirect. Everywhere else the word is "collection".
- `cairn status` exists in the CLI but isn't built.

## Read before you touch

| File | Area |
| --- | --- |
| `docs/context/scanning.md` | `scanner.py`, `rules.py`, `collections.py`, `scheduler.py`, `manifest.py`: file status, moves, path rules, safety nets, runs and claims |
| `docs/context/proofs.md` | `ots.py`, `proofs.py`, the `casefold` function in `database.py`, `cairn verify`: stamping, the proof store, upgrade, verify |
| `docs/context/panel-and-alerts.md` | `control_panel/`, `notify/`, `main.py`, `app_settings.py`, `panel_url.py`, **the alert and accept code in `scanner.py`**, `cairn accept`: accept actions, review pages, health, alerts, settings |

New rules for one of these areas go in its file. What a change did, and why, goes in its OpenSpec archive.

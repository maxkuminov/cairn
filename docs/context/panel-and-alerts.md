# Panel, health and alerts: rules that must hold

Read this before changing `src/control_panel/`, `src/notify/`, `src/main.py`, `app_settings.py`, `panel_url.py`,
`compute_health`, or the alert and accept code in `scanner.py`. The full requirements
are in `openspec/specs/web-panel/` and `alerting/`. Most past defects here had one shape: **a surface stated something it
had never computed.** Show a neutral or unknown state instead.

## Accepting changes

- There is one count (`_alert_badge_count`) and one action per kind: **Accept change** (`/review/adopt-changed`) and
  **Accept deletion** (`/review/stop-tracking`), plus `/file/{id}/accept` for one row. The event log is read-only history;
  there is no "acknowledge", and new files need no action.
- **Every accept in the panel carries a fingerprint of what the operator was shown**, and `_guarded_accept` computes it again under the
  write lock. A missing or different fingerprint, a running operation or a locked database refuses the action and changes
  nothing. A new accept route must go through it.
- One `_read_population` snapshot supplies the rows, the counts, the confirmation text and the fingerprint. Never take a
  number next to an action from a second query.
- The action is a constant of the route, never input. The folder scope is input, so it is bound into the fingerprint, and
  the accept then acts on the ids that were just hashed. `_in_scope` is the only place the folder rule is written.
- No bulk action in the panel spans collections. A bulk action that covers rows the page doesn't list says how many.
- After an accept, the return address is one of two fixed pages. `from` only selects which one, and the folder scope is
  added only as a percent-encoded query value. Never build a redirect host or path from input.
- **`cairn accept` has no such guard.** It accepts every change and every deletion of the collection, closes all its open
  events and shows nothing first; without `--collection` it does so for all collections. It only refuses while an
  operation is running.

## What the panel says

- Coverage is a share of present files in `perfile` collections. "All confirmed" requires every one of them to be
  complete. `pending` reads "Queued to stamp" and `incomplete` reads "Pending confirmation"; never add them up.
- Pages are owner-scoped and answer 404 for someone else's collection, without saying that it exists.
- Capped lists state the true total. `_results_context` serves both the full page and the htmx fragment, so the two can't
  disagree.
- An `interrupted` run is normal after a restart: show it muted, never as a failure, and never as the last scan.
- `runs.error_sample` holds shortened diagnostic text, not usable paths.
- Path rules: a proposal shows which files it would reach before it is stored. "Don't flag future changes…" appears only
  on ordinary changed files in a Locked collection.
- "Scan now" and "Stamp all" run in the background with their own session (`_run_operation`).

## Health

- Freshness counts `kind='scan'` runs only; stamps and upgrades must not refresh it. A collection is fresh if a scan
  completed within `max(2 × cadence, floor)`, or if one is running and its claim is live. The grace period covers only a
  collection that has never been scanned.
- All of this is read in one statement per collection. Separate reads can miss a scan that commits in between.
- **`/healthz` covers the whole installation; the panel covers the viewer's collections.** It answers 200 `ok`, 503
  `degraded` (a collection is stale) or 503 `error` (the database is unreachable).
- The health pill starts as "Checking…" and fails closed: a failed poll never leaves "Healthy" on the screen.

## Alerts

- **An alert may never be lost because of a convenience.** Dispatch happens after the commit and can't fail a scan, but it
  also swallows errors, so anything that raises before `send` loses the alert silently. The settings lookup and the link
  each have their own guard: a link failure sends the alert without a link and keeps the loaded mail settings.
- Alerts go out for a missing file in any mode, a flagged change (including a file that came back different), possible
  corruption, a mass change, a refused root, and a scan that couldn't list a directory with tracked files beneath it. The
  last two go out at most once a day per collection, counted from the last attempt. **A run that is `partial` only because
  single files were skipped, or that failed for another reason, sends no alert**: the panel shows it, and a failed scan
  eventually makes `/healthz` stale.
- No user text goes into an HTTP header (ntfy gets a JSON body), and control characters are removed from mail headers.
- Links come only from `panel_url.panel_link`; never build one by hand. A bad `CAIRN_PUBLIC_URL` counts as unset at
  startup but is refused in the settings form.
- Settings in `app_settings` win over the environment (`effective_settings`); `public_url` is validated again on every
  read.
- Only mail is finished. The other channels are scaffolded. Before enabling Signal, move its key out of `alert_json`.

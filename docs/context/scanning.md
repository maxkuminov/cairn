# Scanning: rules that must hold

Read this before changing `src/services/scanner.py`, `rules.py`, `collections.py`, `scheduler.py` or `manifest.py`. The
alert dispatch and the accept functions are also in `scanner.py`: for those, read `panel-and-alerts.md` too. The full requirements
are in `openspec/specs/integrity-scanning/` and `scan-scheduling/`.

## What a file's status means

- A quick scan compares size and mtime, and hashes only what differs. Silent corruption keeps both, so only a **deep**
  pass (`deep=True`, weekly by default, `verify_cadence_seconds`, 0 = off) finds it. A quick scan never promotes
  an untouched `new` file to `ok`.
- The one open item in Cairn is the **issue**: a file whose status is `modified` or `missing`. `new` is not an issue.
- **A file with an open `modified`, `corrupted` or `restored_changed` event is never recorded `ok` or `new`.** Status is
  the only thing that keeps an unaccepted change visible. In a scan, every write of `ok` to an existing row
  goes through `_healthy_status`, except a return to the kept contents (`_return_to_prior`), which closes the open events
  in the same commit, and the end-of-pass step that releases a row whose event was closed during the pass. The end of the pass states the rule again as an `UPDATE`. `import-manifest` keeps it too.
- `worm` (shown as **Locked**) flags every change. `churn` (**Working**) records ordinary changes again quietly. The
  stored values are still `worm` and `churn`.
- **Possible corruption is flagged under both policies:** the digest changed while the size is the recorded one and
  the mtime is too, or none is on record → event `corrupted`, status `modified`.
- **A restored file is hashed before it is believed.** Different bytes → `modified` plus an open `restored_changed`
  event, in both modes.
- The contents on record before an unaccepted change are kept in `files.prior_*`. They are set once, never overwritten,
  and cleared by an accept or a return. A file found back at the kept digest closes its own issue, so a row with kept
  contents is hashed on every pass.
- `auto_baseline_new` promotes `new` files to `ok` on a deep pass only, and only those that were already `new` before
  that pass. It never stamps again.

## What a scan must not conclude

- **An unreachable or empty root is refused, never read as "everything deleted"** (`ScanRefused`: the run ends `error`
  and no file changes). "Empty" means no file Cairn can track while records exist. `cairn scan --allow-empty` is the
  deliberate override. Test fixtures that delete a collection's only file need a second file.
- **A directory that can't be listed shields only the files beneath it**: they can't become missing, everything else is
  judged as usual, and the run is `partial`. A nested mount that vanishes while the root still has files is not refused: its
  files read as missing. A file that is listed but can't be examined is seen (never missing) and
  never promoted.
- **A mass change is not absorbed.** When a pass has quietly re-recorded at least `CAIRN_MASS_CHANGE_MIN_FILES` (200) and
  `CAIRN_MASS_CHANGE_PERCENT` (25; 0 turns it off) of the tracked files, all of them become issues. Changes covered by a
  path rule count too.
- A name that isn't valid UTF-8 can't be stored in SQLite. `_db_storable` skips it at the top of the walk, before any row
  exists, and the run is `partial`. Such a collection stays `partial`; that is correct.

## Moves

`_reconcile_moves` treats a missing file and an added file as one move only when `(sha256, size)` matches exactly one of
each in the same pass. Zero-byte files are excluded, and anything ambiguous stays missing + added. The surviving row keeps
its history and proof, is not stamped again, and gets one informational `moved` event. The scanner never touches the
proof store: the healing sweep moves the proof later (`proofs.md`).

## Path rules (`src/services/rules.py`)

- A rule means "ordinary edits to matching files are expected": a Locked collection then records them quietly. The
  scanner consults rules in exactly one place, the hash-compare branch, after the return and corruption checks.
- **A rule covers nothing else and resolves nothing**: not a deletion, not possible corruption, not a changed return, not
  a file with an open alert or one already `modified`. Adding or removing a rule changes no file and no event.
- Two things were left out on purpose, so don't add them casually: a rule for deletions (it would throw away the digest a
  returning file must be compared with), and closing open issues when a rule is created (it changes files the operator
  was not shown).
- `rules.py` is the only statement of the grammar. A pattern with no literal character is refused. Patterns compile to
  atomic groups so that matching stays bounded. `load()` never raises, and an unknown `effect` does nothing.

## Runs and claims

- **One operation per collection.** Scans, stamps and upgrades each claim the collection's run slot (`claim_run`). The
  claim is a lease: a heartbeat on progress plus a keepalive, and a check before every batch commit. A new code path that
  writes files or proofs must claim it too. CLI operations refuse when the slot is held; they don't wait.
  Known gap: `cairn import-manifest` rewrites recorded digests without a claim, so never run it while an operation is
  running.
- `collections.claim_is_live` and `RUN_HEARTBEAT_TIMEOUT_SECONDS` (15 minutes) are the one definition of a live run. The
  health check and both reclaimers share it; never give one of them its own threshold.
- **A scan always reaches a final state.** On failure the session is rolled back before the run is finished, with a last
  `UPDATE` as fallback. A run left `running` blocks every later scan.
- The first progress total is the size of the last completed scan, never `count(*)`.
- At most one deep pass runs per tick. `last_full_scan_at` moves only after a deep pass that ended `ok` or `partial` with
  a complete walk; one that didn't complete waits a day (`_DEEP_RETRY_AFTER`).
- **Blocking work never runs on the event loop.** Hashing, `ots` calls and bundle copies go through `asyncio.to_thread`,
  one at a time.
- Known gap: the scheduler runs the daily upgrade in the same loop as the scans, and scans run one at
  a time. A very long upgrade or scan delays the other collections, which can briefly read stale.

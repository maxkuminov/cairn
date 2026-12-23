# Proofs: rules that must hold

Read this before changing `src/services/ots.py` or `src/services/proofs.py`. The full requirements are in
`openspec/specs/ots-notarization/`. A wrong answer here silently voids the value of a proof, so the adversarial review is
always required.

## Stamping

- Only `perfile` collections are stamped. Proofs are stored at `<proof_store>/<collection_id>/<relpath>.ots`; files are
  stamped through a symlink in `<proof_store>/.staging`, because the collection is read-only.
- States: `none` → `pending` (queued) → `incomplete` (stamped, not yet in Bitcoin) → `complete`. A scan queues only what
  it added or changed, and stamps everything that is `pending`. `cairn stamp --all` or "Stamp all" fills in the rest, and never stamps `incomplete` or `complete`
  files again.
- Stamping is batched (`CAIRN_OTS_STAMP_BATCH_SIZE`, 256). A failed batch falls back to one file at a time, and a stamp
  failure never fails a scan.
- **Only a failure on the final proof path may count as permanent** (`OtsPathError`, which sets the file to `none`), for
  example a name over 255 bytes. Every staging failure is temporary (`OtsError`) and leaves the file `pending`. A wrong
  "permanent" silently loses a proof; a wrong "temporary" costs a retry. The length check measures only the path parts
  Cairn creates below the store root.

## The proof store

- **A stamp never destroys a proof.** `_place_proof` first archives whatever is in the way under
  `<proof_store>/.superseded/<collection>/…`, syncs it to disk, and only then unlinks it. Nothing cleans up the archive.
- An existing proof of the same digest is adopted only after its anchor has been confirmed live. A recorded value never
  replaces that check, and an unclear answer defers without changing anything.
- `files.ots_digest` records what each placed proof commits to. Write it only at placement, adoption or a corroborated
  upgrade, never from an unchecked read.
- **Nothing is stamped into a slot that another row's `ots_path` names.** This is the first decision about a slot, before
  adoption, staging or submission. It compares names without regard to case (the `casefold` SQL function registered in
  `database.py`; such a match counts only if both names are the same entry on disk) and is evaluated under the collection's proof lock.
- **`proofs.heal_pointers` is the only code that relocates a proof.** It runs in the daily upgrade and `cairn upgrade`, and
  brings a moved file's proof to the file's current path. The order is: corroborate the source, publish durably, commit
  the pointer with a compare-and-set, and only then remove the old copy. It also restores a missing proof from the
  archive.
- The proof lock (`flock`) is held for the whole stamping pass. A claim whose lock is held can't be reclaimed. On a file
  system without `flock`, the claim checks before each commit are the only protection, so keep them.

## Verifying

- The explorer backend confirms that the proof's commitment equals the real block's merkle root. **A mismatch or a changed
  digest is never "verified".** An unreachable explorer is "couldn't check", never evidence against the proof.
- `VerifyResult` carries typed outcomes, and the panel and `cairn verify` use the same order of checks: a mismatch comes
  before a transport error, and one valid attestation is enough. Blame a file or a proof only on the basis of a recorded
  digest.

# Proposal: fix-panel-small-ux

## Why

Seven small panel findings (#44 to #50) from the review after `fix-ux-audit-sprint2`: a search that
phones can't reach, a completeness claim that doesn't say what it covers, a slow check with no
feedback, and links that lead nowhere or somewhere unexpected.

## What Changes

- **#44**: the top-bar search shows on phones, on a second row of the top bar.
- **#45**: the collection page and the dashboard tile use the card's wording, "all N present files
  anchored". The counting doesn't change.
- **#46**: a clicked verify row shows "Checking…" and can't be clicked twice while the check runs.
- **#47**: `/verify?file=` with an unknown id shows a notice, the same one for another owner's file.
  A value that isn't a number shows the normal page instead of a raw 422.
- **#48**: "N new" on a collection card opens the file browser filtered to those files. The dashboard
  tile the issue names is gone since `unify-issue-model`; the card count is what is left of it.
- **#49**: the never-stamped verify card links the collection it names.
- **#50**: the health pill no longer shows `/healthz`. It still opens the collections list.

## Impact

- Spec: `web-panel`. Code: `src/control_panel/` (one route, templates, CSS).
- No migration. Hashing, scanning, stamping and verification are untouched.

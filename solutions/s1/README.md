# `s1`: a 10-minute change detector over s0, and freshness on the site

Parent: `s0` (the hourly full refresh, kept as the backstop). One change: **refresh when a member's main moves, found by
a cheap check, instead of only on the hour**, plus the site saying how current it is. No new secret. The code lives where
it runs, in robot_sdk (pinned in [`meta.json`](meta.json)):

- [`.github/workflows/detect-member-pushes.yml`](https://github.com/zacharyyamaoka/robot_sdk/blob/main/.github/workflows/detect-member-pushes.yml)
  + [`tools/refresh/freshness.py`](https://github.com/zacharyyamaoka/robot_sdk/blob/main/tools/refresh/freshness.py):
  every 10 min, `git ls-remote` each member (~2 s for 27 repos), compare main's head with the published graph's
  `sources`. A moved main, a "missing upstream" that became public, or data older than 2 h dispatches
  `refresh-directory.yml`; otherwise `data/freshness.json` is published alone at most every 30 min. Daily it re-enables
  both schedules (GitHub's 60-day inactivity rule).
- [`tools/refresh/refresh.py`](https://github.com/zacharyyamaoka/robot_sdk/blob/main/tools/refresh/refresh.py): writes
  `data/freshness.json` every run; exits 0 on lint failures (a warning annotation), so a red run means the refresh or
  publish broke.
- The V10 docs (`proposals/site-2026-11-24/src/v10/freshness.jsx`): "Data as of … · members checked …" on the Health
  page and in every footer; members that are stale, or private ("can't refresh: private repo"), listed and marked.
- Ready, not rolled out: [`notify-robot-sdk.yml`](https://github.com/zacharyyamaoka/robot_sdk/blob/main/.github/workflows/notify-robot-sdk.yml)
  (reusable) + `tools/refresh/install_push_hook.py` + [`docs/freshness.md`](https://github.com/zacharyyamaoka/robot_sdk/blob/main/docs/freshness.md):
  once Zach makes one fine-grained token (robot_sdk only, Actions: read and write), one command puts the push hook in
  every public member and latency drops to ~2 min.

Expected: worst staleness after a push from ≤ ~60 min (+ cron delay) to ≤ ~10 min (+ cron delay) + ~2 min rebuild;
`site_current` passes on more snapshots. The frozen scorer takes one snapshot, so the latency itself is measured
separately (`evidence.latency`).

Known limits: GitHub delays and sometimes skips `*/10` crons under load; private members (robot_bt, robot_fleet,
robot_model_viz, cad-exporter) can't refresh from CI at all (marked on the site); the gates s0 fails for reasons a
trigger can't fix (lint, coverage, CI, PyPI, links) are unchanged.

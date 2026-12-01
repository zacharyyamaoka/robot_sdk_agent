# Ideas (the queue)

Each idea says what it should move and by how much. Cross a line off with the solution id that tried it; never
delete it.

## I'll try

- [x] ~~The simplest thing: one hourly workflow in robot_sdk that clones every listed repo, regenerates graph.json,
  lints, rebuilds the page and publishes to gh-pages when it changed~~ → `s0`. Fresh (worst 0 h at scoring), lint
  clean, graph true, site current right after a run (ruler v2: 5 of 10 gates); fails coverage, the missing robot_collision upstream, links, CI and PyPI (none of which a cron can fix). A score taken minutes after a peer push fails site_current until the next run (04:39 vs 04:44 rows).
- [x] ~~**Change detector, no secret**: poll every member's main cheaply and refresh only when one moved~~ → `s1`
  (robot_sdk 04a2f5e). A `*/10` cron was the plan; measured: GitHub ran s0's hourly cron only 15 times in 5 days (gaps
  of 6-15 h) and the new `*/10` never fired in 25 min, so the detector is a self-chaining workflow_dispatch loop (2-min
  `git ls-remote` checks, re-dispatch after ~50 min, `*/30` cron only to restart it). Push → robotsdk.dev in ~2-4 min.
  Also publishes data/freshness.json (data as of, members checked, stale / can't refresh: private repo) and stops
  turning the refresh red on lint failures. Every public member scored 0 h at s1's snapshot; only private ones lag.
- [ ] **Private members' snapshots**: robot_bt, robot_fleet, robot_model_viz, cad-exporter can't be cloned by CI, so
  their rows are whatever a local lane last committed (robot_bt is `-dirty`, which nulls `max_stale_hours`). Either a
  read-only fine-grained token for those repos as a robot_sdk secret, or a local (Zach's machine) publisher of just
  their rows. Zach's call (a secret / visibility).
- [ ] **Push-triggered refresh** (READY in s1: `notify-robot-sdk.yml` + `tools/refresh/install_push_hook.py` +
  robot_sdk docs/freshness.md; waits on one token from Zach): a tiny workflow in each package (`on: push: branches: [main]`) that sends
  `repository_dispatch` (type `package-pushed`) to robot_sdk; s0's workflow already listens for it. Expect: worst
  staleness from ≤ ~1 h (cron) to ≤ ~2 min; `site_current` passes on most snapshots. Needs: a fine-grained token with
  `contents: write`/dispatch on robot_sdk stored as a secret in each package (Zach: a secret).
- [x] ~~Missing upstream: a package pinned before its first public push (robot_collision, 2026-11-24) crashed s0's clone and turned the run red~~ → s0 @ 101156e keeps it from the last good graph (`upstream: "missing"`); ruler v2 scores it once (`upstream_public`).
- [ ] **Missing-upstream nudge**: when `upstream_public` is red for more than a day, open an issue on robot_sdk naming the package and its publish script. Expect: the gate's red time shrinks; the push itself stays Zach's.
- [ ] **Weekly discovery sweep**: list the owner's public repos, flag any whose pyproject names robot-msgs or which
  carry a `robot-sdk.toml` and that the directory doesn't list; open an issue (or a PR adding the pin) on robot_sdk.
  Expect: `listed_all` red → issue within a week (today: dataclass_coverage, gripper-collision-tuner).
- [ ] **Dead-link PRs**: robotmsgs.com's per-type pages (`/types/<module>/<Type>/`) 404 for 13 types; either the
  robot_msgs site generates them or `docs_url` points where they exist. A PR to robot_msgs. Expect: `links_alive` green.
- [ ] **Release-lag PRs**: for each package whose pyproject version is ahead of PyPI, open an issue/PR that tags the
  release (the publish workflows run on `v*` tags). Expect: `pypi_current` from 13 lagging to 0. Needs: Zach's yes per
  release (a package release reaches other people).
- [ ] **CI-red triage**: for each listed package with a red workflow on main (robot_msgs `site`, robot_reach,
  sim2real, traj_compare at s0), open an issue with the failing job's log tail. Expect: `ci_green` moves only when
  the packages are fixed; the issue is the lever this agent owns.
- [x] ~~**Cron keepalive**~~ → `s1` (each detector loop re-enables both schedules): GitHub disables scheduled workflows after 60 days with no repo activity; the push trigger
  usually prevents it, but a monthly no-op commit or `gh workflow enable` check would make it certain.
- [ ] **Continuous scoring**: a scheduled workflow here that runs `tools/rda.py evaluate` every few hours and commits
  the row, so `max_stale_hours` becomes a distribution over time instead of one snapshot (ruler v2 could gate on its
  p95).
- [ ] **Commit the graph on robot_sdk main too**, once the lanes there stop editing it: keeps main's
  `site/data/graph.json` (and the generated README tables) current, not just the live site.
- [ ] **publish_pages.py interplay**: robot_sdk's local `site/publish_pages.py` builds on the *local* gh-pages ref,
  so after a bot publish its push is non-fast-forward until it fetches. A PR to the site lane: start from
  `origin/gh-pages`.
- [ ] **Adopt blackbox_agent's viewer** (fold + Pages workflow) instead of this repo's small page, once its fold
  reads a ledger with list-valued `failed_gates`.

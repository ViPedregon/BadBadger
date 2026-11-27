# Prioritized backlog and defect register

P0: data loss, disclosure, or a generally unplayable release. P1: a broken
core choice, ending, or recovery path. P2: significant friction or missing
operational evidence. P3: deferred expansion. Record reproduction evidence and
a regression test before closing a defect.

## Ordered backlog

| Rank | Work | Exit condition | Status |
|---|---|---|---|
| 1 · P1 | D01: keep explicit convoy orders playable during model outage | All visible authored convoy suggestions advance their intended branch with a failing provider, without weakening consent or location checks | Fixed in dev; baseline HTTP and browser suite green on Ubuntu and Windows |
| 2 · P1 | G01–G07: put all three endings through one browser release gate | Fresh separate saves, visible suggestions, route-specific costs, one ending, and persisted recap; retain the existing retry/archive tests | All four journeys pass on Ubuntu and Windows at `91f6847`; full Windows gate red (D04) |
| 3 · P2 | D02: establish deployed revision and safe smoke-check path | Identify live SHA via a read-only deploy view or trusted record; use isolated disposable save for gameplay, never a shared production save | Open; public reachability checked |
| 4 · P2 | G01/G04/G06: short uncoached playability pass | Note where the next action is unclear, orders misread, or outcome attribution surprising; turn repeatable friction into tests | After browser gate |
| 5 · P2 | G10: characterize the companion development branch | Compare equivalent fresh and existing-save journeys, including resolving a conditional order without a dead end; integrate selectively only if it makes the current chapter clearer | Deferred behind core loop |
| 6 · P2 | G08/D03: prove beta operational readiness | Restore a backup into an isolated environment including archive and duplicate-turn receipt; confirm how test access, usage limits and deployment rollback would work | Open before external beta |
| 7 · P3 | G11: subsequent chapter, new systems and art | Discuss scope after playability evidence; no implementation in this release | Parked |

## Open/active defects and gaps

| ID | Severity | Reproduction or evidence | Expected | State |
|---|---|---|---|---|
| D01 | P1 defect | On `772ae3b`, Blackbarrow at the Gatehouse with a configured dialogue adapter timing out: submit the displayed `tell Captain Horace oversee a controlled crossing` or `tell Captain Horace hold the convoy`. Investigation stays unresolved. Matilda's high-track command does not have the same failure. | All three exact visible commands are interpreted deterministically, then subject to ordinary engine safeguards. | Fixed in dev; red/green HTTP regression, baseline browser CI green |
| D02 | P2 evidence gap | Public Render health endpoint returns 200; protected root returns 401 and exposes no revision. Repo config disables auto-deploy; main HEAD cannot establish production identity. | Know the deployed revision and demonstrate isolated play without mutating a shared save. | Open |
| D03 | P2 readiness gap | Source supports backup/restore and tester accounts. Live offsite backup, restored copy and tester isolation are not evidenced by public checks. | Verify restoration and isolated access before external invitation. | Open |
| D04 | P2 verification failure | On Windows CI at `91f6847`, the older chapter-selection/investigation/resume test still showed `Working` five seconds after New game; all four new journeys passed. | New game starts and the existing investigation/resume workflow completes under the full Windows gate. Reproduce in isolation and in the suite; capture timings if it recurs. | Open; cause and production impact unknown |

No other confirmed defects are asserted from documentation alone.

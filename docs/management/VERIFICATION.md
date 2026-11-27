# Verification and roadmap

## Baseline audit

- Original dialogue/CLI prototype shipped through [PR #1](https://github.com/ViPedregon/BadBadger/pull/1).
  October development added a persisted browser application and Blackbarrow;
  `19837ce` merged beta play, tester isolation and recovery. November main
  added shared-save backup and order handling, ending at `772ae3b`.
- `feature/character-order-decisions` at `8e8d4d0` is three commits and
  roughly 1,158 insertions ahead of that main baseline. It adds companion
  profiles, plan discussions, conditioned decisions and persuasion. Do not
  infer that a later commit date means these behaviors run in production.
- On November 24, 2026, [Render health](https://badbadger.onrender.com/healthz)
  replied HTTP 200 with `{"status":"ok"}`; the [game entry](https://badbadger.onrender.com/)
  replied HTTP 401 with a Basic auth challenge. This verifies reachability
  and an access gate, not deployed SHA or gameplay. No production game
  action, deployment or data access was performed. `render.yaml` defines a
  persistent disk and sets auto-deploy off; dashboard settings remain unverified.
- Existing sources: [chapter](../../BLACKBARROW.md), [beta roadmap](../../BETA-ROADMAP.md),
  [playtest](../../PLAYTEST.md), [technical testing](../../TESTING.md),
  [browser](../../WEB.md), and [service](../../SERVICE.md).

## Verification ledger: November 24

| Revision | Evidence | Limit |
|---|---|---|
| `772ae3b` (main) | [Hosted beta checks passed](https://github.com/ViPedregon/BadBadger/actions/runs/41744072047). Local pinned runtime: 191 passed out of 200 collected. | 8 browser setup errors: this container denies the Chromium Unix socket; 1 optional Caddy skip. |
| `8e8d4d0` (companion development) | [Hosted beta checks passed](https://github.com/ViPedregon/BadBadger/actions/runs/43512555597). Local pinned runtime: 205 passed out of 218 collected. | 12 browser setup errors for the same environment restriction; 1 Caddy skip. This does not establish integration readiness. |
| `dottie/playable-baseline` | Local pinned runtime: 192 passed out of 201 collected, including a new HTTP test: all three displayed convoy orders choose the right route during a provider timeout, questions still do not commit, and retry does not double-apply. On the base revision the two Horace cases fail. | 8 Chromium setup errors, 1 Caddy skip. Run branch CI before calling browser regression verification complete. Production unchanged. |

## Verification ledger: November 26

- Baseline `ae36a0c`: [beta checks 45491495277](https://github.com/ViPedregon/BadBadger/actions/runs/45491495277) completed successfully on Ubuntu and Windows. Ubuntu ran 201 tests, with only the optional Caddy deployment drill skipped. D01's provider-timeout regression passed in the HTTP suite; do not infer that this was a live provider test.
- Browser route gate `91f6847` on `dottie/browser-route-gate`: four independent Playwright journeys start the chapter through the browser and click visible suggestions for crossing, holding, and the high track with and without a grain guard. They assert the route-specific cost, disappearance of competing choices, correct optional-guard result, and the same completed recap after a web-server restart and reload. Existing retry and archive tests are unchanged.
- Local Python 3.12 sweep: 205 collected, 190 passed, 3 optional skips (Caddy and two OpenAI SDK wiring checks), 12 browser setup errors because the system Chromium launcher points to a missing executable. The environment rejected the Playwright download (HTTP 403). No local browser assertion passed in that environment.
- The [standard Windows/Ubuntu browser CI](https://github.com/ViPedregon/BadBadger/actions/runs/45862236498) verified the candidate under Ubuntu Chromium against a local temporary web server: 204 passed, including all four new journeys and archive/retry coverage; the optional Caddy drill was skipped. The [Windows job](https://github.com/ViPedregon/BadBadger/actions/runs/45862236498/job/140055938588) passed all four new journeys but finished with 203 passed, one failure and one optional skip. The existing chapter-selection/investigation/resume test timed out after five seconds with the New game notice still showing `Working`. The same test passed on Windows at `ae36a0c`; the cause is unconfirmed. Reproduce the isolated test and full Windows suite with temporary saves. If the timeout recurs, capture request/response and server timing before changing the assertion. In parallel, identify the deployed revision and a safe smoke path read-only (D02). Uncoached play and production verification remain open; no deploy, merge or production save changed.

## Repeatable verification strategy

1. Use an isolated checkout and temporary saves. Start with the test setup in
   [TESTING.md](../../TESTING.md). For platform parity, use Python 3.12,
   the deployment requirements, the web test extra and Chromium.
   Do not pass a real AI key. Before fixing a defect, reproduce it on the
   recorded base; add a focused test that fails pre-fix and passes post-fix.
2. Run `python -m unittest discover -s tests -v` with Chromium and optional
   AI dependencies installed. Separate real-browser results from mocked
   provider and engine results; record exact skips and reasons. Caddy is
   optional locally; run its HTTPS drill before treating a new deployment
   path as proven.
3. Browser release smoke: in separate fresh saves, play controlled crossing,
   high track (with and without grain guard) and hold. Confirm visible
   guidance, an attributable outcome with its cost, chapter end and persisted
   recap after reopening. At least once restart the server and restore/resume;
   also exercise question versus consent and a failed provider. Expected
   costs and supported commands are in [BLACKBARROW.md](../../BLACKBARROW.md).
4. Check Windows and Linux CI for the candidate SHA; a configured workflow
   is not a green run. Do not use deployment or paid workflows for routine
   verification. Use local fixtures, not production state.
5. Record SHA, environment, command, tests passed/failed/skipped, observed user
   result, and remaining gaps. A production smoke test requires authorized
   isolated access that does not change the owner's save. Promotion itself
   requires explicit approval.

## Roadmap, gated by outcomes

| Stage | Goal | Exit criterion |
|---|---|---|
| 1 · Stabilize | Finish the existing North Road loop | Provider-outage order regression covered; all three routes finish from the browser; recovery proven; no known P0/P1 |
| 2 · Make choices legible | Give each companion a clear point of view and make costs easy to understand | Uncoached player finishes and explains choice, costs and autonomy; incorporate only companion branch changes with demonstrated benefit |
| 3 · Prepare closed beta | Protect saves and keep test access, rollback and usage predictable | Deployed revision identified, isolated recovery drill verified, usage and any owner decisions documented; seek approval before production actions |
| 4 · Consider expansion | Decide what chapter or consequence players want next | Observed play evidence and explicit scope decision; no campaign expansion before that |

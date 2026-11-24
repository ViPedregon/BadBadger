# Product requirements: Gravenholt playable beta

**Target:** Make **Blackbarrow: The North Road** one coherent, satisfying,
replayable chapter before expanding the campaign.

**Player promise:** As Victor Gravenholt, understand a time-sensitive convoy
problem, learn enough from Matilda, Horace and the road to weigh three defensible
plans, give an explicit order, then see who did what and at what cost. Return to
the same game without losing decisions or context. Matilda and Horace are
distinct, capable allies, not dispensers of identical text.

## Player journey

1. Start or resume Blackbarrow in the browser. The situation, deadline, journal,
   and useful first move are apparent without a walkthrough.
2. Consult the companions or examine local evidence. Either route informs
   judgment; investigation is not a mandatory sequence of hidden unlocks.
3. Decide at the Gatehouse. The three routes each sacrifice something: guards
   and daylight for a controlled crossing; grain left behind on the high track;
   time and stores when holding at the Gatehouse. Asking is not consenting.
4. Read the outcome and its costs. On the high track, optionally secure the
   grain without pretending it arrived. Companions can make independent
   decisions; their actions are not credited to the player.
5. Reach a clear ending, resume after interruption, or deliberately start over
   without losing the previous playthrough.

## Requirements and release bar

- Deterministic game rules, not generated dialogue, own irreversible changes,
  time, knowledge and outcomes. A supported exact command remains playable
  offline and when a configured dialogue service is unavailable.
- Responses state whether an action happened, why it was refused, and what
  action remains available. Menus and checking the journal do not consume time.
- Every branch ends; the ending reflects the committed route and actual
  witnesses. Saves and archives preserve player-visible progress and decisions.
- A fresh player can reach an ending without coaching in a target 10–20-minute
  session, explain the cost of their choice, and locate their resumed game.
  These are playtest goals, not claims from automated tests.
- A release candidate requires all route and recovery checks on the same commit,
  no open P0/P1 player blockers, and a confirmed rollback/restore path before
  proposing production deployment for approval.

## Scope boundary

Relay Crisis remains a regression fixture and optional prototype, not part of
Gravenholt canon. Defer new chapters, combat, unrestricted task planning,
portraits, and wider campaign content. Existing companion experiments are
candidates to evaluate, not a commitment to ship wholesale. Development branches
only until approved; no paid services, production merges/deployments, real
provider calls, or irreversible operations as part of routine verification.

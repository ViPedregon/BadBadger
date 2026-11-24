# Functionality inventory and acceptance

Audit baseline: GitHub `main` at [772ae3b](https://github.com/ViPedregon/BadBadger/commit/772ae3b22bfee82c95438d68aa653c78abe704cf),
November 24, 2026. **Implemented** means in this source revision, not proven live.
**Partial** means code exists but important behavior or operating evidence is
missing. Tests named below are the repeatable starting point.

| ID | Feature / baseline status | Observable acceptance criteria | Primary evidence |
|---|---|---|---|
| G01 | Browser onboarding and chapter selection / Implemented | Fresh Blackbarrow opens with objective/time and a usable next action. Existing Relay stays Relay until confirmed switch; chapter title and suggestions then match the active game. Cancel leaves the save as is. | `test_web_browser`, `test_new_game` |
| G02 | Travel and field investigation / Implemented | Moving to Causeway or High Track spends authored time. Local examination adds observed evidence; remote examination is refused without inventing knowledge. A player may instead ask companions and still commit a plan. | `test_blackbarrow` |
| G03 | Companion identity, dialogue, and knowledge / Implemented, generated fidelity partial | Matilda and Horace offer distinguishable practical advice, travel only when free, and do not reveal facts they cannot know. Asking for information does not authorize action. Generated text cannot set world state or expose protected fields; live prose quality needs separate validation. | `test_blackbarrow`, `test_knowledge_boundaries`, `test_gravenholt_lore`, `test_web_ai` |
| G04 | Three convoy resolutions / Implemented, availability defect | Each visible explicit order works in the correct location with provider on, off, or failing; invalid location explains the refusal; questions/negation never commit; the first valid plan disables alternatives. Each route records a distinct cost and reaches an ending. | `test_blackbarrow`, `test_web_ai`, D01 |
| G05 | Grain guard and objective stages / Implemented | High track reveals optional guard at the Gatehouse; accepting marks grain guarded, not delivered. Other routes do not activate it. Ending without it correctly records it incomplete. | `test_blackbarrow` |
| G06 | Clock, independent action, and endings / Implemented | Information screens cost no time; time pressure eventually affords independent action; the recap does not credit Victor for an NPC decision; the aftermath ends even if optional work is skipped. | `test_blackbarrow`, `test_playability` |
| G07 | Session recovery and archives / Implemented | Reload/restart retains transcript, choice and objective. A duplicate submission or lost response commits once. Resuming an archive preserves the outgoing game and the selected archive resumes at its own decision point; stale tabs cannot silently overwrite it. | `test_archives`, `test_web_browser`, `test_new_game` |
| G08 | Separate tester saves and backups / Partial operational rollout | Two test users cannot see each other's saves, receipts or archives; backup/restore into a separate directory reproduces the correct game. External tester deployment and offsite restore are not established. | `test_testers`, `test_tester_backup`, `test_backup_download` |
| G09 | Optional model interpretation and dialogue / Partial | Simulate accepted intent, provider failure, and delayed/duplicate responses; no invalid destination or consent override; a failed provider leaves explicit actionable instructions usable. Live quality and cost behavior are not claimed. | `test_web_ai`, D01 |
| G10 | Companion cards, conditional plans and persuasion / Dev only | If promoted, a fresh game surfaces who is available, what alternative a companion proposes, what evidence satisfies the condition, and what actually changes; existing saves recover and offered plans stay completable. | `origin/feature/character-order-decisions` at `8e8d4d0`; branch-only tests; separate integration gate |
| G11 | Post–North Road progression / Not implemented, deferred | No implied next playable chapter at the ending. Future continuation requires a separate approved scope and a tested carry-forward of outcome and state. | [BLACKBARROW.md](../../BLACKBARROW.md) |

An implemented row can have open defects. Reclassify only after reproducing
acceptance conditions on a named revision. Do not treat a passing scripted path
as evidence that a first-time player understands it.

---
id: plans
title: Master Implementation & Remediation Plans
category: developers
summary: Single unified master file tracking all implementation, import, and remediation plans for TortoiseBots-extended.
tags: [plans, roadmap, performance, bugfixes]
---

# TortoiseBots-Extended — Master Implementation & Remediation Plans

## PlayerBots donor audit

**Status** - All three Antigravity reviews are complete. Findings are based on source review. Implementation proposals are pending maintainer review. [Turtle VMaNGOS port contract](developers/vmangos-port-issue.md) | [Change and commit history](CHANGELOG_HISTORY.md)

| Reviewer | Donor snapshot | Module boundary |
| --- | --- | --- |
| Agy1 | `tortoise-wow-T-imothy-playerbots` at `0fb4d7c38d82c738bfc92ce75188d37e36632cc9` | `modules/mod-playerbots` |
| Agy2 | `twow-playerbots-Shyalya` at `deada5f33018d2bbddf21d07601e89c5469a5dcd` | `modules/mod-playerbots` |
| Agy3 | `vmangos-ileboi-playerbots` at `27fad4e8088993bf925ed69b300255a5656302d5` | `src/game/PlayerBots` |

Target baseline is `vmangos-bots` at `c0f7fc690` plus the current working tree. Pending work includes stability, configuration, and targeted combat and movement improvements. Preserve reaction timing, update cadence, combat priorities, explicit orders, and effective existing tactics.

### Issue: missing result for an unknown guild order type

The MSVC Release build reports C4715 in `OrderSearchShows`. Preserve the existing rules for Farm, Buy, Craft, and Enchant. Return false for any other value so the search has a defined result. The source fix was compiled, linked and deployed in the VMaNGOS Release x64 rebuild. The previous warning was absent.

### Pending stability and configuration review

| Proposal | Target evidence and acceptance |
| --- | --- |
| Preserve coordinates on navmesh lookup failure (T-imothy `7c3405b4`). | `ai/playerbot/WorldPosition.cpp:1673` asserts on a missing navmesh query and writes the nearest point before checking success. Limit the fix to rejecting failed lookups. Preserve successful results, path selection, and retry timing. Verify that missing queries, invalid polygons, and failed or non-finite results leave the input unchanged. |
| Verify AI value-cache ownership (T-imothy `7c3405b4`). | Trace callers of `ClearExpiredValues()` in `runtime/PlayerbotRuntimeFacade.cpp:297` and the manager's spatial prewarm batch joins. This is a source review only. Any follow-up must preserve cache freshness, update cadence, and parallelism and show no regression in bot response time. |
| Align the module log-level default (implemented). | The template, startup and missing-key defaults, and configuration guide use level 1 (Basic), as confirmed by the maintainer. |

### Issue: preserve responsive bot movement

An absent or failed navmesh lookup can corrupt the requested position, repeated chase evaluation can disturb pursuit, and taxi handoff can choose a flight master for the wrong departure node. The approved scope is the failure guard, same-target pursuit correction, and taxi departure validation. The three changes are implemented locally and source-reviewed. The VMaNGOS Release x64 build linked successfully and both repack executables passed CLI smoke checks. In-game verification is pending. Preserve decision cadence, action priorities and explicit orders. Verify the three behaviors independently before deploying the integrated repack build.

### Pending combat and movement improvements

| Priority | Proposal and donor commit | Acceptance |
| --- | --- | --- |
| First combat candidate | Stabilize pursuit of the same target at the same chase distance (ileboi `3df725109`). | Verify the angle convention at `ReachTargetActions.h:448,1069`. Reuse the active chase angle only while target and desired distance still match. Compare time to first movement and first melee action, visible jitter, and immediate retargeting. Keep charge, swim handoff, pack positioning, and intentional facing changes. |
| High | Match the flight master to the selected departure node (Shyalya `9fa86b4d`). | Validate candidates in the existing `MovementAction::UseTaxi` handoff. Test hubs with several candidate NPCs, unknown nodes, route restrictions, and intentional taxi cheats. Measure time to departure. Keep lookup work within taxi handoff. |
| Medium | Keep the approach point stable for stationary NPCs and objects (T-imothy `b68dddd3`). | Reuse the existing stable travel offset if it respects the current interaction range. Compare path rebuilds and time to interaction across repeated approaches. Preserve moving-target pursuit and recompute promptly when the target moves. |
| Verify first | Check stopping coordinates aboard a moving transport (ileboi `3df725109`). | Confirm the stop-packet coordinate convention on both hosts and reproduce a desync before changing `PlayerbotAI::StopMoving`. Compare stopping on land and aboard boats or zeppelins. Preserve immediate stop and movement commands. |

Compare each candidate against the current build under the same scenarios. Preserve first-action latency and immediate responses to new targets and orders. Keep the existing action priorities and update frequency.

Record the issue, donor commit where applicable, and verification evidence for each accepted change. Compile and runtime verification remain subject to maintainer approval for this audit.

> **Plan Policy:** All implementation, import, and remediation plans for `TortoiseBots-extended` are maintained in this single unified master file. **Never** create separate `.md` files for individual plans.
> **Read-Only Reference Flag:** `C:\Users\Admin\AntigravityProfiles\Projects Twow\Turtle wow core\tortoise-wow-original-dev` is strictly read-only — zero Turtle WoW custom spells, talents, items, or policies are altered.

---

## Plan Status Overview

| Plan / Stage | Status | Scope | Notes |
| :--- | :--- | :--- | :--- |
| **Stage B** — TortoiseBots Crash, BG & Gameplay Fixes | **DONE** | `TortoiseBots-extended` (Items 7–13) | Applied, built, and deployed (`c17d7661f`) |
| **Stage C** — TortoiseBots Performance & Zero-Alloc | **DONE** | `TortoiseBots-extended` (Items 14–20) | Applied, built, and deployed (`c17d7661f`) |
| **Stage D** — TortoiseBots Build Isolation & CMake Hygiene | **DONE** | `TortoiseBots-extended` (`C1`, `M8` DONE) | `C1` & `M8` fixed (`2026-12-16`) |
| **Stage E** — ComfyCraft Audit Fixes | **DONE** | `TortoiseBots-extended` (Items 23–26) | Code, SQL, docs & preflight verified (`2026-12-15`) |
| **Stage F** — Database Save & Cleanup Reliability | **IN PROGRESS** | `TortoiseBots-extended` + `core` (`Stage 1–2` **DONE**; `Stage 3` **PLANNED**) | `aiplayerbot.conf.dist.in` pacing (`1000` / `10`) & `PlayerbotFactory.cpp` serialization built (`2026-12-16`); `Stage 4` removed |

---

## Stage B — TortoiseBots Crash, BG & Gameplay Fixes (`DONE`)

7. **`CheckMountStateAction.cpp` (`85f03fed4`):** Null-check `AllianceflagStand` / `HordeflagStand` before `IsWithinDistInMap` in `CanMountInBg()`.
8. **`DruidTriggers.h` & `RogueTriggers.h` (`697c48d30`, `edc0c0223`):** Guard `target->IsInWorld() && target->GetMapId() == bot->GetMapId()` before dereferencing stealth targets.
9. **`BattleGroundTactics.cpp` (`de4923aca`, `f86c51434`):** AV `captainDead` objective reset in `check objective` + `startNewPathFree` reverse direction based on distance to objective.
10. **`BattleGroundTacticsAV.cpp` & `BattlegroundStrategy.cpp` (`c37c7481f`, `ab9ea2373`):** `getDefendersCount(..., 30.0f, true)` + skip own-faction AV banners & single-bot ninja-cap election + `"bg check flag"` in `AlteracStrategy::InitCombatTriggers`.
11. **`MovementActions.cpp` & `Stances.cpp` (`3ee50db95`, `98b2651c9`, `9ade32e10`):** Remove redundant `+ obj->getOrientation()` in `ChaseTo`, symmetric `[angle - PI/4, angle + PI/4]` melee spread, and `TurnBackStance` centroid `atan2`.
12. **`UseConsumableAction.cpp` (`21a264cc2`):** Check `knownFlaskAuras` before `ITEM_SUBCLASS_FLASK` so Vanilla/Turtle flasks with `SubClass == 0` are classified properly.
13. **`UseItemAction.cpp` (`6012fa7e7`), `GenericSpellActions.h/.cpp` & `CureTriggers.h` (`e52e28a45`):** `GetDistance3dToCenter(go)` + direct `gameObject->Use(bot)` for portals/objects; `CurePartyMemberAction::GetTarget()` validation/reset & `PartyMemberNeedCureTrigger` `checkInterval = 1`.

---

## Stage C — TortoiseBots Performance & Zero-Alloc Optimizations (`DONE`)

14. **`Engine.cpp` & `Action.h`:** Zero-alloc `PushAgain` (reuse `ActionNode*`), zero-alloc `MultiplyAndPush(std::vector<NextAction> const&)`, remove dead `actionName`, and return `const std::string&` from `ActionNode::getName()`.
15. **`Engine.h` & `Engine.cpp`:** Cache `manual bool`/`manual int` `Value` pointers for `force rebuff` and cache `defaultActionsCache` in `Engine::Init()`.
16. **`AiObjectContext.h` & `NamedObjectContext.h`:** Replace `std::ostringstream` / `std::stringstream` with stack-buffered `std::to_chars`.
17. **`NamedObjectContext.h`:** Switch `NamedObjectContext::created` to `std::unordered_map`, `NamedObjectContextList::contexts` to `std::vector`, and add flat `lookupCache`.
18. **`ValueMacros.h` + hot callers:** Add `AI_VALUE_REF` / `AI_VALUE2_REF` / `PAI_VALUE_REF` / `PAI_VALUE2_REF` and migrate hot read-only callers (`PlayerbotAI.cpp`, `AttackerCountValues.cpp`, `MovementActions.cpp`).
19. **`PlayerbotAIPackets.cpp` & `Engine.cpp`:** Lock-free `handlers.find(opcode)` fast-reject before `m_botPacketMutex` in `AddPacket()`, and `Engine::LogAction()` early-out before `vsnprintf`.
20. **`TravelValues.cpp/.h`, `MaintenanceValues.h`, `NearestUnitsValue.h`, `ItemCountValue.cpp`:** `static const` `gatheringSkills`, interval tuning (`CanSell`/`CanAHSell`/`NeedTravel`/`NearestUnits`), and `ItemCountValue` sharing `AI_VALUE2_REF(..., "inventory items", ...)`.


---

## Stage D — TortoiseBots Build Isolation & CMake Hygiene (`DONE`)

> **Status:** `C1` and `M8` fixed (`2026-12-16`).

21. **`C1` (`DONE`) — Isolate `TortoiseBots` from the shared `modules` CMake target (`TortoiseBots.cmake:401-438`):** Stop applying `cxx_std_17`, `MANGOSBOT_ZERO=1`/`CMANGOS=1`, and `target_precompile_headers(... botpch.h)` (which force-includes `cmangos-compat-shim.h`) to the shared `modules` library target. Give `TortoiseBots` its own isolated `STATIC` library target linked into `modules` / `mangosd` so `mod-twow-*` modules are not polluted.
22. **`M8` — Remove duplicate & stale paths in `TortoiseBots.cmake` (`TortoiseBots.cmake:282-283,475-476`):** Remove duplicate `commands/BotCommandContext.cpp` entry and non-existent `${CMAKE_SOURCE_DIR}/src/game/MapNodes` and `${CMAKE_SOURCE_DIR}/src/game/Protocol` include directories.

---

## Stage E — ComfyCraft Audit Fixes (`DONE`)

23. **Warrior Charge Movement Guard (`PlayerbotAI.h/.cpp`, `MovementActions.cpp`; donor `dbba0e7e657e11891a33fcd711b1d7519b9c7bae`):** Add `PlayerbotAI::IsCharging()` checking `!bot->IsStopped()` and active symbolic `CHARGE_MOTION_TYPE` (declared in both VMaNGOS and native Turtle `MotionMaster.h`), kept separate from `CanMove()` so `UpdateAI` does not call `StopMoving()`, guard `MoveTo2()`, `Follow()`, and `ChaseTo()` ahead of any path/spline/stop side effects, and preserve legacy `EFFECT_MOTION_TYPE` handling at the existing `ChaseTo()` `MoveChase` fallback.
24. **Single-Target Harmful Damage/DoT Per-Effect Immunity (`PlayerbotAISpells.cpp`; donor `4ef215be823f93589d5a2b5ac6490891f30e5e22`):** Keep existing healing/non-damage per-effect checks, whole-spell `IsImmuneToDamage`/`IsImmuneToSpell` checks, and `GenericSpellActions.cpp` unchanged; extend per-effect `IsImmuneToSpellEffect` only for wholly immune single-target harmful direct-damage/DoT spells (excluding AoE/chain via `IsAreaOfEffectSpell()` and `EffectChainTarget > 1`, ignoring purely self-targeted `TARGET_UNIT_CASTER` effects, and honoring `effectMask`). Preserves partial-effect spells (e.g., Frostbolt on a snare-immune boss); note Serpent Sting on mechanicals is already covered by stock core whole-spell poison dispel immunity in `Unit::IsImmuneToSpell`.
25. **Warrior/Rogue Ranged DPS Weights (`data/sql/world/20261215230000_world.sql`; donor `dbba0e7e657e11891a33fcd711b1d7519b9c7bae`):** Non-destructive, idempotent world migration inserting default `rgddps = 7` (Warrior specs `1, 2, 3`) and `rgddps = 5` (Rogue specs `10, 11, 12`) only when the matching `(id, name, class)` row exists in `ai_playerbot_weightscales` and no `rgddps` row already exists in `ai_playerbot_weightscale_data` (no unique key; uses `WHERE NOT EXISTS`, preserving custom values). Previously generated ranged candidate pools refresh on the existing regenerable-cache rebuild process (`AiPlayerbot.GenerateItemCaches = 1`); live stat scoring applies immediately on restart. Apply `data/sql/world/20261215230000_world.sql` standalone via the realm's existing world SQL procedure after confirming matching seeded specs (`tools/prepare_vmangos_migrations.py` handles preflight and character SQL staging only; VMaNGOS native module SQL auto-updater is intentionally absent).
26. **Equipment candidates and wand policy (`RandomItemMgr.cpp`, `WandPolicy.h`; gear donor `f96226e`):**
    - **Verified & Fixed:** Exclude `ITEM_CLASS_ARMOR` + `ITEM_SUBCLASS_ARMOR_MISC` items with weapon `InventoryType` (`INVTYPE_WEAPON`, `INVTYPE_2HWEAPON`, `INVTYPE_WEAPONMAINHAND`, `INVTYPE_WEAPONOFFHAND`, e.g. item `7009`) in `IsRandomGearCandidate()`, `CanEquipItemNew()`, and persisted `BuildEquipCache()` load (using `sObjectMgr.GetItemPrototype(itemId)` so missing-prototype rows and deliberate `INVTYPE_HOLDABLE`/shields are preserved).
    - **Evaluated & Already Covered:** Reactive wand stop for urgent heals is already handled by `WandPolicy.h` (`HealerWandAllowed`, `StopWandAction`, `ShootSleepMs`) and `PriestStrategy` (`"wand blocks cast"` / `"healer wand not allowed"` at `ACTION_CRITICAL_HEAL + 4`).

---

## Stage F — Database Save & Cleanup Reliability (`PLANNED`)

> **Status:** Planned (`2026-12-16`). `aiplayerbot.conf.dist.in` updated (`RandomBotUpdateInterval = 1000`, `RandomBotsMaxLoginsPerInterval = 10`); `Stage 4` removed.

27. **Startup Bot Login Pacing (`ai/playerbot/aiplayerbot.conf.dist.in` — `DONE`):**
    - Updated `AiPlayerbot.RandomBotUpdateInterval` from `500` to `1000` and `AiPlayerbot.RandomBotsMaxLoginsPerInterval` from `30` to `10` (capping startup bot logins at 10/sec instead of 60/sec, removing the need for Stage 4 C++ login-backpressure code).
28. **Stage 1 — Core Connection Recovery, Transaction Guards & Spell Upsert (`core`):**
    - Tracked in `core/docs/PLANS.md` (`Stage D / Stage 1`): `!mMysql` reconnect/null guards, `BeginTransaction()` check, `CommitTransactionDirect()` return value, worker shutdown drain, and `character_spell` upsert (`REPLACE INTO` / `ON DUPLICATE KEY UPDATE`).
29. **Stage 2 — `PlayerbotFactory` Orphan-Item Cleanup Serialization (`TortoiseBots-extended` — `DONE 2026-12-16`):**
    - Move `ai/playerbot/PlayerbotFactory.cpp:181-189` (`DELETE ii FROM item_instance ii LEFT JOIN character_inventory ci ...`) from unkeyed `CharacterDatabase.PExecute(...)` onto `owner_guid`'s serial queue, and exclude `mail_items` and `auction` so active mail/auction items are not deleted.
30. **Stage 3 — Restored-Copy Verification & Transactional Storage (`core` + `characters` SQL):**
    - Verify **Stage 1 + Stage 2 + `aiplayerbot.conf` pacing (`1000` / `10`)** on a restored DB copy under 1,000-bot load; evaluate `MyISAM` → `InnoDB` migration + `m_transactionalSchema` deadlock retry (`tortoise-wow-T-imothy-playerbots`) if full ACID rollback is needed.

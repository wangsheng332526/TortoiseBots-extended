---
id: changelog-history
title: Change & Import History
category: developers
summary: Chronological history of TortoiseBots-extended changes, fixes, and donor imports.
tags: [changelog, history, imports]
---

# TortoiseBots-Extended — Change & Import History

## 2026-12-16 - Stage 2: Startup Bot Pacing & Serialized Orphan-Item Cleanup

- **Startup Bot Login Pacing (`ai/playerbot/aiplayerbot.conf.dist.in`):** Updated `AiPlayerbot.RandomBotUpdateInterval` (`500` → `1000`) and `AiPlayerbot.RandomBotsMaxLoginsPerInterval` (`30` → `10`) to cap startup login bursts at 10 bots/sec.
- **Serialized `PlayerbotFactory::PruneDuplicateEquipRows` (`ai/playerbot/PlayerbotFactory.cpp`):** Wrapped both `character_inventory` duplicate-slot cleanup and `item_instance` orphan cleanup in `CharacterDatabase.BeginTransaction(guid)` / `CommitTransaction()` under `TORTOISEBOTS_VMANGOS_HOST`, and added `LEFT JOIN mail_items` / `LEFT JOIN auction` guards (`mi.item_guid IS NULL AND a.item_guid IS NULL`) so active mail/auction items are preserved.
- **Verification:** `git diff --check` passed; out-of-tree Release build (`mangosd.exe`, `realmd.exe`) succeeded in `vmangos-test-builds/build-tortoisebots`.

## 2026-12-16 - Focused commit history

- Updated `AGENTS.md` to keep independent changes in separate commits and preserve donor provenance.

## 2026-12-16 - Basic module logging by default

- The configuration template and runtime fallback use log level 1 (Basic). Explicitly configured levels continue to apply.

## 2026-12-16 - Guild order search fallback

- Guild order search rejects an unrecognized order type with a defined result. The existing Farm, Buy, Craft, and Enchant rules are preserved. The subsequent VMaNGOS Release x64 build linked both executables without this C4715 warning. Both deployed binaries passed the version check.

## 2026-12-16 - Responsive bot movement fixes

- Navmesh correction now preserves the requested position if a mesh is unavailable or the nearest-point lookup fails. Successful results retain the existing ground filters and coordinate mapping. Source adapted from T-imothy `7c3405b4`.
- Taxi handoff now selects an interactable flight master that serves the planned departure node. It uses the existing nearby NPC list and preserves fare handling and the existing taxi options. Source adapted from Shyalya `9fa86b4d`.
- Combat reach actions now use the angle relative to the target and reuse it during an active chase at the same requested distance. The existing movement timing and chase overrides still apply. Source adapted from ileboi `3df725109`.
- Read-only VMaNGOS migration preflight matched the source and converted world fingerprints. Seven port contract tests passed. The integrated VMaNGOS Release x64 build of `mangosd` and `realmd` compiled and linked successfully with static TortoiseBots and 17 other static modules. Both deployed binaries passed CLI smoke checks. The build reported an existing missing return warning in `runtime/GuildOrderSearchPolicy.h:118`. Neither live database nor in-game behavior was exercised.

## 2026-12-16 - PlayerBots donor audit and outstanding local work

- Started a source-only audit of the T-imothy, Shyalya, and ileboi PlayerBots modules. The [master plan](PLANS.md#playerbots-donor-audit) contains donor snapshots, findings, and acceptance checks.
- Completed the Agy2 source review. It chiefly identified safeguards already in Extended. The independently checked Shyalya taxi handoff proposal remains in the master plan.
- Completed the Agy1 T-imothy source review. Recorded navmesh, cache ownership, banner throttling, and gameplay proposals in the master plan.
- Completed the Agy3 ileboi source review and consolidated all three reviews in the master plan. Recorded movement, priest progression, and opt-in combat proposals. The audit changed documentation only.
- Repaired the front matter in this file and the master plan.
- The checkout also carries local realm guidance in `AGENTS.md` and a shipped log-level value of 1 in `conf/tortoise_bots.conf.dist`. The template still labels level 2 as the default. These pending edits predate the audit.
- Evidence for the audit is source review and documentation validation. Build, deployment, database, and in-game evidence remain pending.

### Turtle VMaNGOS port commit ledger

This ledger covers the port series through audit baseline `c0f7fc690`. Detailed change entries continue below. For subsequent work, record each commit and its player or operator impact here, with the corresponding plan and verification state when applicable.

- `c0f7fc690` (2026-12-16) build(cmake): remove duplicate BotCommandContext.cpp and stale include paths (M8)
- `90c371b68` (2026-12-16) fix(bots): BotWorkerPool safety, leak fixes, mail DB transactions, and Auto Shot guard
- `2fbd4e51f` (2026-12-15) docs: record ComfyCraft audit fixes and donor attributions
- `26026e697` (2026-12-15) fix(sql): add default Warrior and Rogue ranged DPS weightscales
- `6dc3f19b3` (2026-12-15) fix(gear): reject ARMOR_MISC items with weapon inventory slots
- `fe5803d9b` (2026-12-15) fix(spells): narrow per-effect immunity check to single-target damage/DoTs
- `c4b5b1328` (2026-12-15) fix(movement): guard Warrior Charge spline against movement overrides
- `67b2b1a53` (2026-12-15) fix(cmake): isolate mod_tortoisebots static target from shared modules
- `cca0ad501` (2026-12-15) docs: add unified PLANS.md tracker and update manifest
- `b404b9ab5` (2026-12-15) docs(agents): enforce vmangos-test-builds as exclusive test build root
- `aa9882a78` (2026-12-15) fix(ai): qualify RtiTargetValue::Calculate() in CalculateFocus to prevent stack overflow
- `c17d7661f` (2026-12-15) fix(vmangos): register staged character migrations in module_migrations ledger
- `57020af60` (2026-12-15) feat: emit OnBotLogin and OnBotLogout ScriptMgr hooks for module integration
- `43792cce6` (2026-12-14) fix(vmangos-port): align remaining SQL columns and namespace BG paths
- `9f72b2d28` (2026-12-14) Add WorkerPool/TravelWorkers conf options and thread-safety locks
- `e4cc50a8e` (2026-12-14) Port PlayerbotAI features, runtime optimizations, and changelog history
- `6c8dcba19` (2026-12-14) Fix VMaNGOS SQL column names in runtime and playerbot queries
- `399834bc1` (2026-12-14) Update TortoiseBots for VMaNGOS core and enable playerbots by default
- `c2dcae73a` (2026-12-14) feat(vmangos-port): port TortoiseBots Extended to Turtle VMaNGOS core

> **Read-Only Reference Flag:** `C:\Users\Admin\AntigravityProfiles\Projects Twow\Turtle wow core\tortoise-wow-original-dev` is strictly read-only. All Turtle WoW custom spells, talents, items, and policies (`PetSpellRankPolicy.h`, `CcMarkHoldPolicy.h`, `Polymorph: Turtle`/`Pig`, etc.) were preserved untouched.

---

## 2026-12-15 — ComfyCraft Audit Fixes (Charge Guard, Immunity Checks, Ranged Weights, Misc-Armor Weapon Filter)

- **Warrior Charge Movement Guard (`ai/playerbot/PlayerbotAI.h`, `ai/playerbot/PlayerbotAI.cpp`, `ai/playerbot/strategy/actions/MovementActions.cpp`; donor `dbba0e7e657e11891a33fcd711b1d7519b9c7bae`):** Added `PlayerbotAI::IsCharging()` checking `!bot->IsStopped()` and active symbolic `CHARGE_MOTION_TYPE` (declared in both VMaNGOS and native Turtle `MotionMaster.h`), kept separate from `CanMove()` so `UpdateAI` does not trigger `StopMoving()`, guarded `MovementAction::MoveTo2()`, `MovementAction::Follow()`, and `MovementAction::ChaseTo()` ahead of any path/spline/stop side effects, and retained the existing `EFFECT_MOTION_TYPE` check at the `ChaseTo()` fallback. The movement wiring test checks that the Charge guard runs before the paths can change movement.
- **Single-Target Harmful Damage/DoT Per-Effect Immunity (`ai/playerbot/PlayerbotAISpells.cpp`; donor `4ef215be823f93589d5a2b5ac6490891f30e5e22`):** Preserved existing healing/non-damage per-effect checks, whole-spell `IsImmuneToDamage` / `IsImmuneToSpell` checks, and `GenericSpellActions.cpp` unchanged; added `IsAreaOrChainSpell()` (using `IsAreaOfEffectSpell()` and `EffectChainTarget > 1`) and narrowed the new per-effect `IsImmuneToSpellEffect` check to wholly immune single-target harmful direct-damage/DoT spells (skipping purely self-targeted `TARGET_UNIT_CASTER` effects and honoring `effectMask`). Preserves partial-effect spells (e.g., Frostbolt on a snare-immune boss); Serpent Sting on mechanicals is already covered by stock core whole-spell poison dispel immunity in `Unit::IsImmuneToSpell`.
- **Warrior & Rogue Ranged DPS Weights (`data/sql/world/20261215230000_world.sql`; donor `dbba0e7e657e11891a33fcd711b1d7519b9c7bae`):** Non-destructive, idempotent world migration inserting default `rgddps = 7` (Warrior specs `1, 2, 3`) and `rgddps = 5` (Rogue specs `10, 11, 12`) only when the target `(id, name, class)` row matches in `ai_playerbot_weightscales` and `rgddps` is absent in `ai_playerbot_weightscale_data` (`WHERE NOT EXISTS`; no unique key, preserves custom values). Updated `world` digest in `data/vmangos/baseline.json`. Previously generated ranged candidate pools refresh on the existing regenerable-cache rebuild process (`AiPlayerbot.GenerateItemCaches = 1`); live scoring applies immediately after restart. Apply `data/sql/world/20261215230000_world.sql` standalone via the realm's existing world SQL procedure after confirming matching seeded specs (`prepare_vmangos_migrations.py` handles preflight and character SQL staging only; VMaNGOS native module SQL auto-updater is intentionally absent).
- **Invalid `ARMOR_MISC` Weapon Slot Filter (`ai/playerbot/RandomItemMgr.cpp`; donor `f96226e`):** Rejected `ITEM_CLASS_ARMOR` + `ITEM_SUBCLASS_ARMOR_MISC` items with weapon `InventoryType` (`INVTYPE_WEAPON`, `INVTYPE_2HWEAPON`, `INVTYPE_WEAPONMAINHAND`, `INVTYPE_WEAPONOFFHAND`, such as item `7009`) in `IsRandomGearCandidate()`, `CanEquipItemNew()`, and persisted `BuildEquipCache()` load (via `sObjectMgr.GetItemPrototype(itemId)`, preserving missing-prototype rows and deliberate `INVTYPE_HOLDABLE`/shields).
- **Urgent Heal Wand Stop Evaluation:** Verified `WandPolicy.h` (`HealerWandAllowed`, `StopWandAction`, `ShootSleepMs`) and `PriestStrategy` (`"wand blocks cast"` / `"healer wand not allowed"` at `ACTION_CRITICAL_HEAL + 4`) already handle urgent heal wand interruption; no duplicate heuristic added.

---

## 2026-12-15 — Fix Stack Overflow in `RtiTargetValue::CalculateFocus`

- **`ai/playerbot/strategy/values/RtiTargetValue.h`:** Qualified the `Calculate()` call inside `RtiTargetValue::CalculateFocus()` as `RtiTargetValue::Calculate()`. Previously, the unqualified virtual call dispatched back into derived overrides (`DpsTargetValue::Calculate()`, `DpsAoeTargetValue::Calculate()`, and `TankTargetValue::Calculate()`), causing infinite mutual recursion until thread stack overflow (`0xc00000fd`).

---

## 2026-12-15 — VMaNGOS Character Migration Ledger (`module_migrations`)

- **`tools/prepare_vmangos_migrations.py` & `docs/developers/vmangos-port.md`:** When `--output` is passed, `prepare_vmangos_migrations.py` now emits `register_module_migrations.sql` to record the 35 staged character migrations in core's `characters.module_migrations` (`module = 'TortoiseBots'`, `filename = '<id>_char.sql'`) and remove any legacy rows for those IDs from `characters.migrations`. This eliminates `WARNING! Database 'characters' has the following extra migrations:` from `Database::CheckRequiredMigrations` (`src/shared/migrations_list.h`) without changing any SQL fingerprints in `data/vmangos/baseline.json`.

---

## 2026-12-15 — ScriptMgr Bot Lifecycle Hooks

- **`57020af60` (2026-12-15 00:21:50 +0100) — `feat: emit OnBotLogin and OnBotLogout ScriptMgr hooks for module integration`:** Included `ScriptMgr.h` in `runtime/BotManager.cpp`, emitted `sScriptMgr.OnBotLogin(player)` at the end of `BotManager::OnPlayerLogin`, and emitted `sScriptMgr.OnBotLogout(player)` in `BotManager::OnPlayerLogout` when `record.enteredWorld` is true.

---

## 2026-12-14 — Follow-Up SQL Alignment, BG Path Namespacing & WorkerPool Config

- **`43792cce6` (2026-12-14 21:38:07 +0100) — `fix(vmangos-port): align remaining SQL columns and namespace BG paths`:**
  - Added `runtime/CoreSqlColumns.h` defining `TORTOISEBOTS_VMANGOS_HOST` vs. TortoiseWoW SQL column macros (`TB_COL_CHAR_DELETED`, `TB_COL_GUILD_ID`, `TB_COL_GUILD_LEADER`, `TB_COL_PETITION_PLAYER`, `TB_COL_PETITION_GUID`, `TB_COL_PET_OWNER`, `TB_COL_INV_ITEM`, `TB_COL_INV_ITEM_ENTRY`, `TB_COL_MAIL_RECEIVER`, `TB_COL_MAIL_ITEM_TEXT`, `TB_COL_AUCTION_BUYER`, `TB_COL_AUCTION_BID`) and content-phase patch mapping macros (`TB_SQL_PHASE_OF_PATCH`, `TB_SQL_TELEPORT_PHASE`, `TB_SQL_EVENT_PHASE`).
  - Migrated non-VMaNGOS fallback SQL branches to those macros in `ai/playerbot/strategy/actions/GuildCreateActions.cpp`, `ai/playerbot/strategy/values/GuildValues.cpp`, `commands/OrderPreview.cpp`, `runtime/AhBotItemPool.cpp`, and `runtime/AhBotService.cpp`.
  - Wrapped battleground waypoint globals (`vPaths_*` / `vPath_*`) in `namespace TortoiseBotsBgPaths` with `using namespace TortoiseBotsBgPaths;` in `ai/playerbot/strategy/actions/BattleGroundTactics.h` and `ai/playerbot/strategy/actions/BattleGroundTactics.cpp` to avoid symbol collisions with VMaNGOS core battle bots.
- **`9f72b2d28` (2026-12-14 21:28:09 +0100) — `Add WorkerPool/TravelWorkers conf options and thread-safety locks`:**
  - Added config options and defaults in `ai/playerbot/PlayerbotAIConfig.h`, `ai/playerbot/PlayerbotAIConfig.cpp`, and `ai/playerbot/aiplayerbot.conf.dist.in`: `AiPlayerbot.AsyncTravelPartitions` (default flipped `false` → `true`), `AiPlayerbot.WorkerPool.Enabled` (`true`), `AiPlayerbot.WorkerPool.Threads` (`0`), `AiPlayerbot.WorkerPool.MaxAutoThreads` (`8`), `AiPlayerbot.WorkerPool.MinBatchSize` (`4`), `AiPlayerbot.WorkerPool.PrewarmCap` (`256`), `AiPlayerbot.WorkerPool.PrewarmCombatValues` (`true`), and `AiPlayerbot.TravelWorkers` (`5`).
  - Wired `workerPoolEnabled`, `workerPoolMinBatchSize`, `workerPoolPrewarmCap`, and `workerPoolPrewarmCombatValues` (pre-warming `possible attack targets` and `nearest friendly players`) into `runtime/BotManager.cpp`, and added `m_botsMutex` (`std::shared_mutex`) in `runtime/BotManager.h` / `runtime/BotManager.cpp` guarding `IsBot` and `IsRandomBot`.
  - Replaced hardcoded travel worker limit with `sPlayerbotAIConfig.travelWorkers` and guarded `unreachableNoted` / `unreachableRefused` with `unreachableMutex` in `ai/playerbot/TravelMgr.h`, `ai/playerbot/TravelMgr.cpp`, `ai/playerbot/TravelNode.cpp`, and `ai/playerbot/strategy/values/FreeMoveValues.cpp`.
  - Guarded `m_pendingEvents` in `runtime/ObservabilityEmitter.h` / `runtime/ObservabilityEmitter.cpp` with `m_pendingEventsMutex`, swapping the batch out before formatting/sending datagrams.

---

## 2026-12-14 — Multi-Account Audit, Bugfix Imports & Performance/Multithreading Overhaul

> **Commit:** `e4cc50a8e` (2026-12-14 20:34:31 +0100) — `Port PlayerbotAI features, runtime optimizations, and changelog history` (67 files changed, +1312 / -495).

### 1. Critical Crash, Freeze & Gameplay Fixes (from `vmangos-ileboi-playerbots`)
- **`a154fc5c6` — Equipment Sorting Crash Fix:** Filtered null `ItemPrototype` entries before sorting and computed stat-weight comparisons in `uint64` in `ai/playerbot/PlayerbotFactory.cpp`.
- **`1819fbcd8` — Sell Action Null/Session/World Guard:** Added `bot`, `item`, `item->GetProto()`, `session`, `session->GetPlayer() == bot`, and `bot->IsInWorld()` guards in `ai/playerbot/strategy/actions/SellAction.cpp`.
- **`37284a538` — Queued `do` Commands, Staggered `equip upgrades` & `chatCommands` Mutex:** Added `m_chatQueuesMutex` in `ai/playerbot/PlayerbotAI.h` and `ai/playerbot/PlayerbotAI.cpp`, queued `d`/`do` as `__pb_do `, and staggered group `equip upgrades` in batches of 4/sec.
- **`64a3f2199` — Channeled / Item Spell Cast AI Delay Fix:** Checked `CURRENT_CHANNELED_SPELL` fallback and `SPELL_STATE_PREPARING || SPELL_STATE_CASTING` in `PlayerbotAI::UpdateAI`.
- **`5435edf66` — Item-Cheat Trigger Flag:** Passed `usingItemCheat` into `BotUseItemSpell` in `ai/playerbot/strategy/actions/UseItemAction.cpp`.
- **`fa0d02b83` — Drink & Regen Improvements:** Returned `true` after `StopMoving()` in `DrinkAction::Execute`, blocked healer drinking when self or heal target is at critical HP in `ai/playerbot/strategy/actions/UseItemAction.h`, and added `"low mana"` -> `"drink"` trigger in `ai/playerbot/strategy/generic/UseFoodStrategy.cpp`.
- **`bca6638ed` — AV Tower Path & Banner Cast Fix:** Enabled `vPath_AV_TowerPoint_Bottom_to_Tower_Point_Flag` in `ai/playerbot/strategy/actions/BattleGroundTactics.cpp` and switched `CheckFlagAv()` to `ai->CastSpell(SPELL_CAPTURE_BANNER, go)` in `ai/playerbot/strategy/actions/BattleGroundTacticsAV.cpp`.
- **`5d6e79803` — Flee Retreat Spline Guard:** Preserved `lastFlee` cooldown and active `DISTANCING_MOTION_TYPE` / `POINT_MOTION_TYPE` retreat splines in `ai/playerbot/strategy/actions/MovementActions.cpp`.
- **`bebe8b282` — Behind Stance Tanking Fix:** Prevented `BehindStance` from spinning when a non-player target is attacking the bot (`ai/playerbot/strategy/values/Stances.cpp`).
- **`e4d01b08b` — Reliable Resurrect Acceptance:** Updated `ai/playerbot/strategy/actions/AcceptResurrectAction.h` and `ai/playerbot/strategy/generic/DeadStrategy.cpp`.
- **`9eedca13c` — Paladin Raid Blessing Combat Triggers:** Updated `PaladinBlessingRaidStrategy::InitCombatTriggers` to use `"raid ..."` actions in `ai/playerbot/strategy/paladin/PaladinStrategy.cpp`.
- **`711f7a27b` — Preserve Strategies on Leadership Pass:** Switched to `ai->Reset(true)` and `"reset"` in `ai/playerbot/strategy/actions/PassLeadershipToMasterAction.h` and `ai/playerbot/strategy/generic/WorldPacketHandlerStrategy.cpp`.
- **`868cc9977` — Reaction Strategy DB Persistence:** Added `sPlayerbotDbStore.Save(ai)` in `ChangeReactionStrategyAction::Execute` (`ai/playerbot/strategy/actions/ChangeStrategyAction.cpp`).

### 2. New Tactical Features
- **`c0da8fce8` — `auto` Stance (Default):** Added `AutoStance` (`tank` for tanks, `near` for healers/ranged, `behind` for melee DPS) as the default stance in `ai/playerbot/strategy/values/Stances.cpp`.
- **`36447aafa` — `focus heal ++Name` (Strict Focus Heal Mode):** Added `"strict focus heal"` in `ai/playerbot/strategy/values/ValueContext.h`, `++Name` strict parsing in `ai/playerbot/strategy/actions/ValueActions.cpp`, `quietSeat` gating in `ai/playerbot/strategy/values/PartyMemberToHeal.cpp`, and `IsStrictFocusHealTargetAllowed()` in `ai/playerbot/strategy/actions/GenericSpellActions.h` / `GenericSpellActions.cpp`.
- **`abdb3bf8e` — Multi-Mark `rti` & `rti cc` Priority Chains:** Extended `ai/playerbot/strategy/values/FocusMarkPolicy.h`, `ai/playerbot/strategy/values/RtiTargetValue.h`, and `ai/playerbot/strategy/values/TargetValue.cpp` to support comma-separated mark priority chains (e.g., `cross,square`) while preserving `TortoiseBots-extended`'s pre-pull, Skull-fallback, and CC-protection rules.

### 3. Performance & Multithreading Optimizations
- **`FleeManager` Ring & Threat Optimization:** Fixed `calculatePossibleDestinations` to step `dist` instead of repeating `maxAllowedDistance`, pre-resolved `ai`, `terrain`, `checkEdges`, and `threatUnits` once, and ordered checks cheapest-first (`ai/playerbot/FleeManager.h`, `ai/playerbot/FleeManager.cpp`).
- **`PlayerbotAIStorage` `std::shared_mutex` & O(1) Removal:** Switched from `std::mutex` to `std::shared_mutex` (Windows SRWLOCK) and made `RemoveAI` O(1) in `runtime/PlayerbotAIStorage.h` / `runtime/PlayerbotAIStorage.cpp`; passed `ai` into `PossibleTargetsValue::IsValid` (`ai/playerbot/strategy/values/PossibleTargetsValue.h` / `.cpp`).
- **Aura & Spellbook Lookup Fast Paths:** Returned `std::vector<uint32> const&` from `ChatHelper::SpellIds` (`ai/playerbot/ChatHelper.h` / `.cpp`), fixed null `aura->GetHolder()` dereference at `PlayerbotAISpells.cpp:216`, replaced 200-bucket aura scans with `GetSpellAuraHolderBounds` in `ai/playerbot/PlayerbotAISpells.cpp`, and probed `PlayerSpellMap::find` directly in `ai/playerbot/strategy/values/SpellIdValue.cpp`.
- **Action `Queue` Vectorization:** Replaced `std::list<ActionBasket*>` with `std::vector<ActionBasket*>` and O(1) swap-and-pop in `ai/playerbot/strategy/Queue.h` / `ai/playerbot/strategy/Queue.cpp`.
- **Travel & WorldPosition Hotspots:** Fixed double `GetArea()` call in `ai/playerbot/WorldPosition.cpp`, short-circuited 40-step direct navmesh probes on >300yd same-map travel in `ai/playerbot/TravelNode.cpp`, fixed `AsyncGuidPosition::areaFlag` type (`uint16`) in `ai/playerbot/GuidPosition.h`, and pre-warmed/locked `TravelMgr::areaLevels` in `ai/playerbot/TravelMgr.h` / `ai/playerbot/TravelMgr.cpp`.
- **Thread-Safety & Parallel Per-Map Spatial Pre-Pass:**
  - Protected `SharedObjectContext` (`ai/playerbot/strategy/values/SharedValueContext.h`), `KeepoutSnapshotCache` (`PossibleTargetsValue.cpp`), and `MasterBotView` (`runtime/WorldThreadQueue.h` with `std::shared_mutex`).
  - Added `m_masterViewDirty` in `runtime/BotManager.h` / `runtime/BotManager.cpp` so `PublishMasterView()` only rebuilds on topology changes.
  - Reused `m_playerGuids`/`m_poolGuids`, removed duplicate `FindPlayerNotInWorld` lookups, and added `BotWorkerPool` in `runtime/BotManager.h` / `runtime/BotManager.cpp` to pre-warm spatial caches (`possible targets`, `possible triggers`, `nearest npcs`) in parallel across disjoint `(mapId, instanceId)` buckets.
  - Throttled per-tick durability repair scans (5s) and ammo refill checks (3s) in `ai/playerbot/PlayerbotAI.h` / `ai/playerbot/PlayerbotAI.cpp`.
- **Agent Rules:** Updated `AGENTS.md` to enforce `tortoise-wow-original-dev` as a read-only custom-content reference flag.

### 4. Batch 2 Bugfixes, Class/BG Fixes & Zero-Alloc Engine Optimizations
- **`85f03fed4` — BG WSG Flag-Stand Null Guard:** Added null checks for `AllianceflagStand` and `HordeflagStand` in `CheckMountStateAction::CanMountInBg()` (`ai/playerbot/strategy/actions/CheckMountStateAction.cpp`).
- **`697c48d30` / `edc0c0223` — Druid & Rogue Stealth Target Guards:** Added `target->IsInWorld() && target->GetMapId() == bot->GetMapId()` guards in `ai/playerbot/strategy/druid/DruidTriggers.h` and `ai/playerbot/strategy/rogue/RogueTriggers.h`.
- **`c37c7481f` / `ab9ea2373` — AV Assault & Single-Bot Ninja-Cap:** Updated `getDefendersCount(..., 30.0f, true)`, added lowest-GUID single-capturer election in `CheckFlagAv()` (`ai/playerbot/strategy/actions/BattleGroundTacticsAV.cpp`), and added `"bg check flag"` (`ACTION_INTERRUPT`) to `AlteracStrategy::InitCombatTriggers` (`ai/playerbot/strategy/generic/BattlegroundStrategy.cpp`).
- **`3ee50db95` / `98b2651c9` / `9ade32e10` — Stance Geometry & Chase Orientation:** Removed redundant `+ obj->getOrientation()` in `ChaseTo` (`ai/playerbot/strategy/actions/MovementActions.cpp`), switched `TurnBackStance` to centroid `GetAngle(centerX, centerY)`, and made `NearStance`/`BehindStance` spread symmetric across `[angle - PI/4, angle + PI/4]` (`ai/playerbot/strategy/values/Stances.cpp`).
- **`21a264cc2` — Vanilla/Turtle Flask Classification:** Checked `knownFlaskAuras` before `ITEM_SUBCLASS_FLASK` in `ai/playerbot/strategy/actions/UseConsumableAction.cpp`.
- **`6012fa7e7` & `e52e28a45` — Portal/GO Use & Cure Validation:** Switched to `GetDistance3dToCenter(go)` and `gameObject->Use(bot)` in `ai/playerbot/strategy/actions/UseItemAction.cpp`; added `CurePartyMemberAction::GetTarget()`/`Execute()` validation & reset (`ai/playerbot/strategy/actions/GenericSpellActions.h/.cpp`) and `checkInterval = 1` on `PartyMemberNeedCureTrigger` (`ai/playerbot/strategy/triggers/CureTriggers.h`).
- **Engine & Context Zero-Alloc Hot Path:**
  - `Action.h` (`const std::string& getName()`), `Engine.h` / `Engine.cpp` (cached `defaultActionsCache`, zero-alloc `PushAgain` & `MultiplyAndPush(std::vector<NextAction> const&)`, cached `force rebuff` value pointers, dead `actionName` removal, `LogAction` early-out before `vsnprintf`).
  - `AiObjectContext.h` & `NamedObjectContext.h` (`std::to_chars` replacing `std::ostringstream`, `std::unordered_map` for `created`, `std::vector` + flat `lookupCache` for `NamedObjectContextList`).
  - `ValueMacros.h` (`AI_VALUE_REF`/`AI_VALUE2_REF`/`PAI_VALUE_REF`/`PAI_VALUE2_REF`) migrated in `AttackerCountValues.cpp`, `PlayerbotAI.cpp`, `MovementActions.cpp`, `MaintenanceValues.h`, and `ItemCountValue.cpp`.
  - `PlayerbotAIPackets.cpp` (lock-free `handlers.find(opcode)` before `m_botPacketMutex`), `TravelValues.cpp` (`static const` `gatheringSkills`), and `TravelValues.h`/`MaintenanceValues.h`/`NearestUnitsValue.h` interval tuning.

---

## 2026-12-14 — Initial Turtle VMaNGOS Port & Schema/Default Adjustments

- **`6c8dcba19` (2026-12-14 16:36:38 +0100) — `Fix VMaNGOS SQL column names in runtime and playerbot queries`:**
  - Added `#ifdef TORTOISEBOTS_VMANGOS_HOST` SQL column mappings across 8 files (49 insertions):
    - `character_inventory` (`item_guid` / `item_id` vs. `item` / `item_template`) and `item_template.quality` in `ai/playerbot/PlayerbotFactory.cpp`.
    - `character_pet` (`owner_guid` vs. `owner`) in `ai/playerbot/strategy/actions/GenericActions.cpp`, `runtime/BotManager.cpp`, and `runtime/CharacterCleanup.cpp`.
    - `petition_sign` (`player_guid` / `petition_guid` vs. `playerguid` / `petitionguid`) in `ai/playerbot/strategy/actions/GuildCreateActions.cpp` and `ai/playerbot/strategy/values/GuildValues.cpp`.
    - `mail` (`item_text_id` / `receiver_guid` vs. `itemTextId` / `receiver`) in `runtime/AhBotSellerAccount.cpp`.
    - `auction` (`buyer_guid` / `last_bid` vs. `buyguid` / `lastbid`) in `runtime/AhBotService.cpp`.
- **`399834bc1` (2026-12-14 16:17:26 +0100) — `Update TortoiseBots for VMaNGOS core and enable playerbots by default`:**
  - Added `#include <optional>` in `ai/playerbot/GuidPosition.h` and documented Windows VMaNGOS test build paths in `AGENTS.md` and `docs/developers/vmangos-port.md`.
  - Updated default settings in `ai/playerbot/PlayerbotAIConfig.cpp` and `ai/playerbot/aiplayerbot.conf.dist.in`: `BotCheats`/`RndBotCheats` (`taxi,item,breath,repair`), `EnableGreet` (`false`/`0`), `ForceActiveWhenNearPlayer` (`true`/`1`), `minEnchantingBotLevel` (`60`), `SyncQuestWithPlayer` (`true`/`1`), `AutoLearnDroppedSpells` (`true`/`1`), and uncommented `botActiveAlone = 10` and `UseWanderAsDefaultFollowStrategy = 1` in the conf template.
  - Added `#ifdef TORTOISEBOTS_VMANGOS_HOST` SQL schema adaptations (`deleted_time`, `guild_id`, `leader_guid`, etc.) in `commands/OrderPreview.cpp`, `commands/Pool.cpp`, `runtime/AhBotSellerAccount.cpp`, `runtime/BotManager.cpp`, `runtime/GuildOrderAccess.cpp`, `runtime/GuildOrderStore.cpp`, `runtime/HireProvisionService.cpp`, `runtime/RandomBotAccountRegistry.cpp`, and `runtime/RandomBotPoolReset.cpp`.
  - Downgraded auto-create character-limit logging in `runtime/RandomBotService.cpp` from `sLog.outError` to `sLog.outDetail`.
- **`c2dcae73a` (2026-12-14 13:37:56 +0100) — `feat(vmangos-port): port TortoiseBots Extended to Turtle VMaNGOS core`:**
  - Initial port from base commit `1fa226756` to the Turtle VMaNGOS host (164 files changed, +1538 / -388).
  - Introduced the VMaNGOS host compatibility boundary (`host/BotChannel.h`, `host/BotOpcode.h`, `host/BotPacketAdapter.cpp`, `host/ModuleVersion.h`, `host/ViscidusDiagnostics.cpp`) and adapted `ai/playerbot/`, `behavior/`, `commands/`, and `runtime/` call sites for VMaNGOS APIs and typed packets.
  - Added port documentation, baseline metadata, migration preflight, and verification tooling: `data/vmangos/baseline.json`, `docs/developers/vmangos-port.md`, `docs/developers/vmangos-port-issue.md`, `docs/manifest.yaml`, `docs/README.md`, `docs/developers/host-api.md`, `docs/server/install.md`, `tools/prepare_vmangos_migrations.py`, `tools/test_vmangos_port.py`, `tools/fixtures/vmangos_opcode/`, and updates to `tools/verify_all.sh` / `tools/verify_tortoise_surface.sh` and wiring tests.

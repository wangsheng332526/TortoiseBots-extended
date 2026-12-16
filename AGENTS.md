# AGENTS.md

## Solo GM realm scope

This workspace serves the maintainer's private solo GM realm with TortoiseBots. Apply the [project realm policy](../../AGENTS.md) to audits and maintenance. Skip commercial and multi-player-only work, player-fairness changes, and restrictions on intentional GM or PTR features. Preserve bot responsiveness and gameplay.

**TortoiseBots** is an optional native PlayerBots module for **Tortoise WoW 1.18.1** (<https://gitlab.com/tortoisebots/TortoiseBots>). The core ([`tortoise-wow`](https://github.com/tortoise-wow/tortoise-wow) — "upstream", "core" and "core PR" mean this repo) must stay fully usable without it.

It is a hobby project built for its owner and interested players: pragmatic, small, working changes beat ceremony.

**Before you start:** every change needs an issue, only complete features go into `dev` (unfinished ones live on a feature branch), branches are named `feat/<topic>`, `fix/<topic>` or `docs/<topic>`, and the pull request description must say plainly, in player words and without code identifiers, what is added, changed and removed (see [`CONTRIBUTING.md`](CONTRIBUTING.md#pull-requests)). Read [`AGENTIC_GUIDELINES.md`](AGENTIC_GUIDELINES.md) and [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Product direction

- **Gameplay/AI gold standard: mod-playerbots.** When behaviour can be better, port the modern mod-playerbots behaviour adapted to 1.12.
- **Player-facing controls follow the owner's spec** in the issue for that command; the issue text is the contract for `.bot action` and the TBM addon.
- **Player control first.** Explicit orders beat automation; a big new feature or system ships behind a toggle, off by default (fixes and smaller behaviour improvements need none).
- **Bots are always alive.** Activity throttling (`DisableActivityPriorities = 0`, `botActiveAlone`) is an opt-in kept for other forks' users, not the direction.

## Turtle VMaNGOS port

Use the [port guide](docs/developers/vmangos-port.md) and its
[feature contract](docs/developers/vmangos-port-issue.md) for the custom VMaNGOS
host. Compare `TortoiseBots-original-dev` for module behavior, the original
Turtle core for host behavior, and the active VMaNGOS core for implementation
and SQL. Treat reference checkouts (`tortoise-wow-original-dev`, `TortoiseBots-original-dev`, `vmangos-ileboi-playerbots`) as read-only. **NEVER edit `C:\Users\Admin\AntigravityProfiles\Projects Twow\Turtle wow core\tortoise-wow-original-dev`** — it serves as the read-only flag for Turtle WoW custom content (spells, talents, items, encounters, etc.) that must not be altered or overwritten; only shared/stock systems present in both may be altered or fixed. Keep changes to host
differences local to adapters where possible, and verify both host layouts
when editing a shared path.

Preserve the converted Turtle world. Review changed SQL against the target
snapshot and use the read-only migration preflight before staging character
SQL. Record source, compile, link, DB and in-game evidence separately.

## Docs (OKF) — read and keep in sync

`docs/` is the source of truth for architecture, commands, configuration, classes and mechanics; start at [`docs/README.md`](docs/README.md) / [`docs/manifest.yaml`](docs/manifest.yaml). The code is the truth when they disagree — fix the doc.

| When you change | Update | Gate |
| :--- | :--- | :--- |
| Commands / actions (`commands/*`, `actions/*`) | [`docs/play/commands/README.md`](docs/play/commands/README.md) | `python3 tools/verify_okf.py` |
| Config (`PlayerbotAIConfig.*`, `aiplayerbot.conf.dist.in`, `conf/tortoise_bots.conf.dist`) | [`docs/server/configuration.md`](docs/server/configuration.md) | `python3 tools/verify_okf.py` |
| Class AI (`strategy/<class>/*`) | the class doc in [`docs/classes/`](docs/classes/) | `python3 tools/verify_okf.py` |
| Host seams, sessions, lifecycle (`host/*`, `runtime/BotManager.*`) | [`docs/developers/host-api.md`](docs/developers/host-api.md), [`docs/developers/architecture.md`](docs/developers/architecture.md) | `tools/verify_penqle_host_contract.sh` |
| Ported donor behaviour | source repo + SHA in the PR description; a new donor project in [`docs/developers/licensing-audit.md`](docs/developers/licensing-audit.md) | — |
| Doc structure | `docs/manifest.yaml`, `docs/README.md` | `python3 tools/verify_okf.py` |
| Observability daemon (`tools/observability`, `runtime/ObservabilityEmitter.*`) | [`tools/observability/README.md`](tools/observability/README.md) | see that file |

## Reading large files

Some files are too big to read whole. Search them first and read only the part you need (`grep -n` for a heading, then `offset`/`limit`):

- `docs/reference/hire-gear.md` (generated, about 360 KB) and `docs/play/dungeon-run-leader.md` (about 260 KB).
- `docs/developers/data/capabilities.tsv` (about 48 KB) is a data table: query it, do not read it as prose.

## Architecture invariants

Full rules and rationale: [`docs/developers/architecture.md`](docs/developers/architecture.md). The ones you will hit:

- The core builds and runs with the module off (`MODULE_TORTOISEBOTS` selects it natively; `BUILD_PLAYERBOTS=OFF`).
- Core code never knows a `Player` is a bot: no `WorldSession::GetBot()`/`m_bot`/`sPlayerBotMgr`, no `if (IsBot())` in core systems. Bot sessions are generic headless transport (`SessionTransport::Headless` via `HeadlessSessionMgr`), never `!GetSocket()`; keep logon-yield/GUID-preemption protections intact.
- Solve it inside the module first; then an existing `ScriptMgr`/lifecycle hook; a new core seam only as a generic concept, kept in the small host boundary, and proposed upstream.
- **Strict SQL & typed packet contracts:** Use `runtime/CoreSqlColumns.h` (`TB_COL_*`) for core tables (VMaNGOS `core` `ASSERT`s on unknown SQL columns) and regenerate `VmangosSessionHandlers.h` (`python vmangos-compat/gen_session_handlers.py <core-root>`) whenever `core` packet handler signatures change.
- Coupling audit on core changes: `rg -n 'GetBot\(\)|SetBot\(|\bm_bot\b|sPlayerBotMgr|PlayerBotEntry' src` must stay explainable.

## Donors and references

Local reference checkouts (`TortoiseBots-original-dev`, `tortoise-wow-original-dev`, `vmangos-ileboi-playerbots`, and `Archive Projects\Turtle wow`) are strictly **read-only**; look `mod-playerbots` code up online. **Harvest behaviour, not architecture**: understand the donor behaviour, check donor commit history for reverts or temporary hacks before porting, reimplement inside `TortoiseBots-extended` (`host/` adapters and `HeadlessSessionMgr` callbacks), test it, and record provenance. Never vendor a donor tree or expand host coupling to ease a port.

- **Concurrency patterns (`vmangos-ileboi-playerbots`):** When fixing bot thread-safety bugs, queue cross-thread packets/chat under a mutex and drain via `std::queue::swap()` on `UpdateAI`, guard shared static caches with `std::shared_mutex`, and synchronize multi-bot group state via central mutex-guarded state maps rather than mutating another bot's `AiObjectContext`.
- **Do NOT** port `ScaleBotActivity()` activity throttling (bots stay alive per `DisableActivityPriorities = 0`) or overwrite `data/sql/{world,character}/` migrations with static `PlayerBots/sql/` dumps.

Lookup order: gameplay/class AI/CC/movement → mod-playerbots; sessions/lifecycle → the current core; Turtle spells/talents/items → core data (DBCs in `../tortoise-docker/data/dbc`, world DB).

## Working rules

- **Configuration:** a key's code fallback (`Get*Default`) must equal the value the shipped template sets, and a commented example must show the value that actually runs — otherwise deleting a line silently changes behaviour. A key that is read but unused says so in the template.
- **SQL:** migrations go to `data/sql/world/` or `data/sql/character/` (the core's updater reads the module source tree, folder names must match `Database.AutoUpdate.*UpdateName`), named `YYYYMMDDHHMMSS_<world|char>.sql`, idempotent. Never edit an applied migration — add a new one.
- **Performance:** nothing per bot tick hits the DB, scans the world or rebuilds strategy graphs; startup caches are built in one pass (O(rows), never item × template loops); expensive diagnostics are opt-in. Measure rather than guess.
- **Edits:** when adding a declaration or line next to an existing one, check `git diff` for accidental removals (`-` lines) before committing; count prepared-statement placeholders against columns.
- **Comments:** write the fix, and a comment only where the code cannot explain itself (a non-obvious *why*: a core quirk, a timing trap, a deliberate trade-off). No comments that narrate the change, restate the code, or point at where it came from (issue/PR numbers, "fixes X", "ported from mod-playerbots", "per review", dates, audit numbers). That history belongs in the commit message and the pull request description.
- **Commit scope:** Keep one independently reviewable fix, feature, or cleanup per commit. Include the documentation and validation needed for that change. When importing a donor commit series, preserve one target commit per donor commit where practical and record the donor SHA.
- **Git:** check `git status --short` before and after; never stage, reset or discard changes you did not make.

## Validation

Use the smallest check that proves the change, and never report runtime behaviour you only read in code.

- Docs/config text only: `bash tools/verify_all.sh` (OKF, surface, wiring, unit and decision-trail tests; ~30 s with 12 parallel test jobs) and `git diff --check`.
- Module C++: one cached build after the batch is coherent — the Docker dev loop in `../tortoise-docker` (`./dev/build-playerbots`, then `./dev/restart-server`; it builds the live `TortoiseBots` checkout). Read that repo's README first; never run destructive Docker/DB commands unless asked.
- Runtime: the smallest relevant check (server boots, module loads, bot enters world and acts, clean logout/shutdown, no DB/session errors in the log).
- Core-seam or build-gating change: module build while iterating, full module ON/OFF matrix before handing over.
- VMaNGOS pre-apply & contract checks: `python tools/prepare_vmangos_migrations.py --core <core-checkout>` (read-only migration preflight), `python -B -m unittest discover -s tools -p test_vmangos_port.py`, and `tools/verify_penqle_host_contract.sh` (note: `--core` legacy PlayerBots check fails by design when `BUILD_PLAYERBOTS=OFF`).
- **All** Windows VMaNGOS test builds and migration staging MUST go exclusively in `C:\Users\Admin\AntigravityProfiles\Projects Twow\vmangos-test-builds` (`build-tortoisebots` with `-DMODULE_TORTOISEBOTS=static -DBUILD_PLAYERBOTS=OFF`, `build-core-only` with `-DMODULE_TORTOISEBOTS=disabled -DBUILD_PLAYERBOTS=ON`, `build-all-modules`, and `staging-repack-sql`). **Never** create test build folders inside `TortoiseBots-extended`, `core`, `Turtle wow modules`, or any individual module folder.

## Reporting

End each task with: files changed (core vs module), any new host hook and why, builds/tests run and what was not run, runtime evidence, open issues and provenance.

## Changelog & Documentation Scope

- **Unified Master Plan File (`docs/PLANS.md`):** Track all `TortoiseBots-extended` implementation, import, and remediation plans in the single unified master file [`docs/PLANS.md`](docs/PLANS.md) (registered in `docs/manifest.yaml`). **Never** create separate `.md` files for individual plans.
- Document every commit, fix, or change made in `TortoiseBots-extended` in this repository's own doc location: [`docs/CHANGELOG_HISTORY.md`](docs/CHANGELOG_HISTORY.md) (alongside [`CHANGELOG.md`](CHANGELOG.md) and the `docs/` OKF sync table above).
- **Do NOT** report or log `TortoiseBots-extended` commits, fixes, or changes in `C:\Users\Admin\AntigravityProfiles\Projects Twow\Twow-Master-Changelog`. `Twow-Master-Changelog` is linked **only** into `C:\Users\Admin\AntigravityProfiles\Projects Twow\Turtle wow server vmangos` to track changes and commits applied to the repack server.

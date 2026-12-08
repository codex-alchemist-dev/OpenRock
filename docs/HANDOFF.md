# HANDOFF: the whole project (OpenRock / MinUI / MCLite / OpenChara / Claude Waifus)

Start here. The full feature roadmap, with a status on every item, is in [ROADMAP.md](ROADMAP.md).
This file is the map: what the project is, where everything lives, the rules, how to set up, and what is broken or unverified.

Compiled 2026-12-08 from: the repos at the SHAs below; seven earlier chat sessions with the owner (read in full by agents); code audits of every repo.
Status words used everywhere: **IMPLEMENTED** (code + tests exist), **PARTIAL** (some of it exists), **PLANNED** (asked for or designed, no code), **PENDING** (the owner asked, not done), **DEAD-END** (researched and proven impossible), **UNV** = nothing verified in a real game client. **Nothing in this project has been verified in-game** except where a doc says so explicitly.

---

## 1. What the project is

A Minecraft **Bedrock** add-on ecosystem built by a studio called **Codex Alchemist** (under "Fireball Everything"; owner Francis Gabriel "-TheDirector" D. Robledo, lead programmer Colin Reed "Cookiesmuch", AI collaborator Claude). The user-facing product is **Claude Waifus (CW)**: a private add-on where players own a roster of anime/game characters ("waifus") as saved data, summon them as followers, organise squads, command them like an RTS, send them to build/mine, level them up, and watch cutscenes. "The important part is claude waifus" (owner).

It grew in layers, each its own repo:

```
Claude Waifus (CW)   private CONTENT mod: 866 characters, classes, quests, UI screens, scripts, art   (namespace cw, character key waifu)
  uses
OpenChara            public ENGINE library (@openchara/core): character DB, squads, tactical AI, RTS cam, build mode, looks, UI base
  uses
MinUI                UI framework: HTML/CSS-like screen language -> Bedrock JSON UI + runtime (HUD, forms, containers, slot buttons)
MCLite               atomic database on Bedrock dynamic properties (A/B slots, checksums, chunked records, indexes)
OpenRock libs (41)   general-purpose gameplay/infra libraries, one repo each (OpenRock-<Name>)
  all built and packaged by
OpenRock             Node mod packager / modloader-like platform: CLI, Crystal DSLs, library system, BDS smoke tests
```

History in one line (owner's words): "Went from making AC V2 to CW to OpenChara, and then a whole modloader." AC = the older **Anime Characters** add-on that CW replaces (one entity per waifu there; CW makes every waifu the SAME entity `cw:waifu` with data-driven look/stats).

## 2. Repos (GitHub org `codex-alchemist-dev`)

| Repo | Role | HEAD at handoff |
|---|---|---|
| OpenRock (public) | packager, CLI, Crystal DSLs, docs, `libs/*` + `vendor/*` as git submodules | see `git log` (handoff commit on top of `bf6d9e3`) |
| OpenChara (public) | engine library | handoff commit on top of `7b7e863` |
| Claude-Waifus (private) | CW content mod | handoff commit on top of `f738cf9` |
| MinUI (public) | UI framework; submodule `vendor/minui`, pinned `df8ac22` in OpenRock; upstream HEAD is newer (`25caa97`) | pin not bumped |
| MCLite (public) | database; submodule `vendor/mclite`, pinned `8cb4462` (current) | |
| 41 x `OpenRock-<Name>` (public) | one library each, submodules under `openrock/libs/` | see ROADMAP section 2 |

The 41 library repos: Abilities, Audio, Behavior, Capabilities, Cinema, Compat, Config, Counters, Datagen, Debug, Dialogue, Economy, EntitySafety, Events, Formation, FMBE, FX, Help, I18n, Input, InventorySerialization, Localization, Loot, MolangSafe, Networking, Notify, Pathfinding, Perception, Permissions, Progression, Quests, Registries, Relations, RouteAnalysis, Saves, ScanScheduler, Schedule, Teams, Terrain, Test, Waypoints.

Library repo HEADs pushed this session: Dialogue `21eb384`, Quests `66859a6`, Abilities `0839b02`, Relations `e8f609c`, Progression `3e16446`, Teams `3400f99`, Counters `4d9a8f5`, Saves `7ed3d2b`.

**Other repos in the same GitHub account are NOT part of this project** (Cdax.Core, Cdax.Modules, ~25 `Module.*`, Constellation.Renderer, Bazaar, Resibo, NewGen, Receipt-System*, Database.Module.Postgres, plus personal repos). They were never covered in the sessions read. If the owner wants them in a handoff, ask.

## 3. Environment recipe (cloud container; the disk is wiped between sessions)

1. Git is behind a proxy: shallow clones, ONE clone at a time, a 429 means retry once. Pushing to a submodule repo needs it attached with `add_repo` (push access).
2. In `openrock`: `npm ci`; then `git submodule update --init --depth 1` (needs all 43 submodules; without them 82 of 97 test commands fail for missing files, not bugs).
3. Tests expect SIBLING folders: `/home/user/OpenRock`, `/home/user/OpenChara`, `/home/user/MinUI` (-> `openrock/vendor/minui`), `/home/user/MCLite` (-> `openrock/vendor/mclite`), and CW as `claude-waifus` or `Claude Waifus`. Create them as symlinks. Never leave `vendor/minui` itself as a symlink (shows as a typechange; restore with `git submodule update --init vendor/minui`).
4. `entities/.entity-dsl-dist` is TRACKED in OpenChara and CW. Never `rm -rf` it. Only untracked `home/` junk inside it may be deleted.
5. Commands (from CW or any mod folder): `node ../OpenRock/bin/openrock.js build|check|export|deploy|dev|log .`. `check --no-test-server` is the gate; the BDS boot smoke test never prints its completion marker here (known).
6. `OPENROCK_UI_LINT=warn` silences the known pre-existing lint `collection_index collision`.
7. Real Bedrock Dedicated Server tests only ever ran on the owner's Windows machine; the Linux BDS install path has NEVER been run.

Tests: OpenRock `npm test` (97-command chain, passed fully with submodules initialised); OpenChara `npm test` (9 files in chain; `controlBar.test.mjs` and `cinemaFlags.test.mjs` exist but are NOT in the chain, add them); each lib `npm test`; CW `node tests/ui-smoke.mjs` and `tests/ac-import.test.mjs` pass; `tests/split-compat.mjs` FAILS off the owner's PC (needs the Windows-only `Anime Characters [patched]` repo at commit c5c3ec3).

## 4. Standing rules from the owner (non-negotiable)

Quoted or paraphrased from the chats. Treat them as orders.

1. **Do what was asked, the way it was asked.** "My words are ORDERS, not suggestions." Never substitute easier or narrower work. If something cannot be done as written, stop and ask; do not improvise. "Don't be a dumbass / half-ass my work." No "correction" wording in plans: write the correct version.
2. **Do not stop.** "Stop stopping. Just do it all." "Run indefinitely unless you need input." "Don't stop until you run out of usage." Only stop for a genuine design/DB decision only the owner can make.
3. **Commit AND push after every working unit**, in whichever repo changed. Use real git rollbacks, never hand-edited reverts. Never discard progress while debugging.
4. **Modular everything.** No giant files or functions. Everything and every system very modular by nature.
5. **Test before involving the owner.** Real tests, plain Node `test(name, fn)` + `assert`; append every test file to the `package.json` chain. Use the standalone BDS server for in-game tests before asking the owner ("only the final product should need ME for testing"). LF endings, 4-space indent.
6. **Never change** (baked into saved worlds): namespace `cw`; character key `waifu`; any character `index`; any rig `index`; pack UUIDs; persisted dynamic-property keys and record formats. `migration/ac-index-lock.json` only ever grows; never edit or delete its entries.
7. **Libraries are general mechanisms and registries, never game design.** Game design belongs to CW's PATCHES. Bedrock APIs come in through injected adapters so logic runs under plain Node.
8. **Boilerplate goes to plan files for Haiku.** The owner delegates repetitive work to a cheaper model through written plans (`docs/haiku-implementation-plan.md`, `migration/HAIKU-HANDOFF.md`). Do not invent classes, stats, or commanders for imported waifus; nobody starts powerful.
9. **You may extend OpenChara/OpenRock/libs** whenever CW cannot do something (the owner confirmed). Screen editing belongs in MinUI. Ask before extending the engine beyond what was asked in a way that changes scope.
10. **READMEs**: what the project is, install, usage, dependencies, credits. No mistake narration, no changelog before v1.0.
11. **No zero-dependency policy.** Use real open-source tools (esbuild etc.); installs should be one-click (Winget). "No need to reinvent the wheel."
12. **Research before building**, and "exhaust all resources" before calling something a dead end. Verify against real sources (Mojang bedrock-samples), do not assume.
13. **In-game claims stay UNVERIFIED-IN-GAME** until the owner confirms.
14. **Fetching beats generating** (skins/portraits/data): fetch real sources, do not invent; estimates must be flagged.
15. **Credits**: Lead Project Head Francis Gabriel "-TheDirector" D. Robledo; Lead Programmer Colin Reed "Cookiesmuch"; Claude (Anthropic); Lead AI Research Assistant Gemini. Codex Alchemist = gamedev and programming studio under Fireball Everything (Fireball Studios = animation).
16. Commit trailer used in this project: `Co-Authored-By: Claude <model> <noreply@anthropic.com>` plus the session link.

## 5. Priorities the owner has stated

1. Claude Waifus is the point.
2. Waifu additions (new characters, `favoriteGifts`, AC imports) are **paused** while the owner waits on more content; focus on **systems: story and cutscene code, RTS, combat code**, etc.
3. OpenRock came first in order; OpenChara/CW were deliberately rewritten onto it later (Track J, done).
4. Build the platform CORRECTLY (full CLI, DSLs, debugger, tests) before features; the owner was angry when tracks were done out of order.

## 6. Current state summary (details in ROADMAP.md)

- **OpenRock**: platform tracks A, B, F, G, H, J (infra), M, N, O, Q done; K (shared runtime add-on) partial; I (package registry), C2 stage 2 (own debug client) planned; E and Q2 never defined. 41 libs: 20 implemented, 8 logic-done-not-wired, 12 stubs.
- **MinUI**: compiler/runtime implemented; **the HUD does not render in-game** (blocks the RTS cursor sprite, toasts, cutscene letterbox); slot buttons partial; inventory-screen button is a dead end.
- **MCLite**: implemented, offline-tested; SQLite/HTTP adapter planned and blocked (Bedrock property access is synchronous).
- **OpenChara**: character DB, squads, orders, formations, perception, playbooks, hunt, army, knockout, looks/forms, RTS mode (drag-select), build mode + ghost blocks + schematics, cinema service, control bars, face kit/lipsync: all coded; ~70% of runtime has no unit tests; nothing in-game verified.
- **CW**: 866 characters (445 AC imports + 421 skin-sourced), 2 classes, 3 quests, 62 rigs, 14 screens, 866 generated spawn eggs, 2 cutscenes, 1 FMBE scene. Skill trees empty, XP curve a placeholder, `favoriteGifts` only for March 7th, animation system research-only.

## 7. Known problems and decisions waiting on the owner

Blockers and bugs:
- MinUI HUD does not render (probe labels exist uncommitted on the owner's PC in `MinUI/rp/ui/hud_screen.json`; do not commit or "fix" without the owner).
- Horse-screen "Codex" button: renders but does not fire (last unanswered request of the container research).
- Red "At least one of your resource or behavior packs failed to load" error never conclusively fixed.
- Squads sometimes keep wandering after a follow order (reported once, unconfirmed).
- Left-click hold is impossible in Bedrock; RTS Select is a hold-to-drag ITEM (`itemStartUse`/`itemReleaseUse`). Hold-drag across the cursor's yaw wrap seam is not handled.
- `migration_charm` item was modernised and needs an in-game check.
- Stale text: `migration/HAIKU-HANDOFF.md` still says 445 characters and no egg recipes; `docs/BUILD.md` contradicts itself on the HUD cursor default (code default is true); `dimensionFollow.js` header stale; `tools/make-satchel.js` writes to a nonexistent path; `docs/libraries.md` omits FMBE and claims the `.dialogue` DSL exists (it does not).

Decisions needed from the owner:
1. **Build mode spec**: the owner's message describing how build mode should work was cut off ("How this will work is some..."). Ask them to resend. Likely intent: waifus executing a schematic (build/mine/chests), confirm.
2. **Combat**: scope and formulas (owner wants "combat CODE").
3. **`.dialogue` DSL** syntax (reuse the Crystal lexer style).
4. **Phase 5**: adopting the new libs inside OpenChara/CW without changing persisted formats.
5. Which of the 12 stub libraries get real implementations; whether to reconcile new lib API names with the Haiku-plan stub signatures.
6. Egg recipes (866 generated, distinct) were never explicitly approved by the owner.
7. Skill-tree design (RPG/Payday-2 style, three categories: Combat, Miscellaneous, Character).
8. Licensing and credits before any public release (`claude-waifus/docs/LICENSES.md`): AC is CC BY 4.0 with required credit wording (missing), Actions & Stuff and Villager News are all-rights-reserved (need permission or re-authoring).
9. In-game spikes and cutscene visual acceptance (section 8).

## 8. What only the owner can verify (in-game)

- OpenChara spikes via `/scriptevent <ns>:spike <name>`: `fov`, `anchor [distance]`, `hud [seconds]`, `screen <w> <h>`, `toast`, `hold`, `invclick`, `scroll`, `ghosts`, `display <block>`, `fmbe [...]`. `docs/BUILD.md` has the 6-step checklist (anchor, cursor, hud, build flow, schematic lifecycle, every exit path restores inventory).
- Cinema spikes S1-S5: camera lock matrix, full-screen backgrounds / HD textures, entity animation on arbitrary entities, multi-player sync + distant chunk loading, `attachToEntity` smoothness on `@minecraft/server` 2.6.0.
- Visual acceptance of any cutscene; look of FMBE ghosts and translucency.
- Everything gameplay: squads, perception, playbooks, hunt, army, knockout, quests, gifts, UI screens.

## 9. Where to read next

| Need | File |
|---|---|
| Every feature and its status | `docs/ROADMAP.md` |
| Migration phases and decisions log | `docs/openchara-cw-migration-plan.md` |
| Boilerplate tasks for the cheap model | `docs/haiku-implementation-plan.md`, `claude-waifus/migration/HAIKU-HANDOFF.md`, `migration/AC-IMPORT.md` |
| Libraries | `docs/libraries.md` and each lib's README |
| DSLs | `docs/crystal.md`, `docs/cinema.md`, `docs/fmbe.md`, `docs/multi-frontend.md` |
| Engine design | OpenChara `docs/`: PATCHES, UI, LOOKS, BUILD, CINEMA, CONTROL_BAR, ANIMATION |
| Character content | CW `README.md`, `PATCHES/`, `docs/ANIMATION-RESEARCH.md`, `docs/LICENSES.md` |

Note: the master plan documents the code comments cite ("OpenRock Mod Packager - Phased Implementation Plan", "OpenRock Ecosystem Expansion Roadmap", the corrective route plan `happy-wibbling-pie.md`) were written on the owner's machine and are NOT in any repo. ROADMAP.md rebuilds them from code comments and chat history. If the owner still has those files, ask for them.

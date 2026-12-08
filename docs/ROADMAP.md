# ROADMAP: every feature the owner asked for, and where it stands

Companion to [HANDOFF.md](HANDOFF.md) (rules, setup, blockers). This file is the feature list.
Status words: **IMPLEMENTED** code + tests exist, **PARTIAL**, **PLANNED** designed/asked, no code, **PENDING** asked, not done, **DEAD-END** proven impossible, **UNV** never verified in a real game client (almost everything).
`[ask #N]` = the owner's own request, numbered in the source notes; quoted phrases are theirs.

Sources: repos at handoff; seven earlier chat sessions (Sept 11 - Nov 4 2026) read in full by agents; code audits. Where history before 2026-09-23 or the start of the AC-to-CW port was not retrievable, that is stated at the end (section 11).

---

## 1. OpenRock: the packager / "modloader" platform

The owner's framing: OpenRock = mod PACKAGER (and potentially MANAGER) like Fabric/NeoForge for Bedrock. JS/Node, manifests, git-submodule libraries, a real CLI, DSLs, a debugger, tests that boot a real server.
The master plan (OR-Phase 0-4, OR-Track A-Q) lived outside the repos; tracks below are rebuilt from code comments and docs.

| Track | What | Status |
|---|---|---|
| Phase 0-4 | kernel (registries), libLoader (topo order), manifest validator, submodules, CLI scaffold | IMPLEMENTED |
| A / A1-A3 | Fabric/Modrinth-style dependency model: `versionRange`, `optional`/`soft`, `breaks`/`conflicts`/`recommends`/`suggests`, own semver, whole-set resolver | IMPLEMENTED |
| B / B2 | 7 API-surface libs (registries, capabilities, compat, config, events, networking, datagen); version-keyed APIs; typed datagen | IMPLEMENTED. PARTIAL: `config.bakeConfig` not called by the build |
| C1 | `openrock log` content-log tailer (`--all --follow --filter`) | IMPLEMENTED, UNV |
| C2 stage 1 | `openrock debug --launch-vscode`: launch.json for Mojang's script debugger, port 19144, source maps | IMPLEMENTED, UNV |
| C2 stage 2 | in-house debug client ("practically an IDE like Godot or Roblox Studio"; hook debugger) [ask #23b, #69g] | PLANNED |
| D / D2 | MinUI v2: full-featured declarative UI + TypeScript/JSX through real `tsc` (see section 3) | IMPLEMENTED (in MinUI) |
| E | never defined anywhere (likely distribution/Winget/UX) | UNKNOWN. Ask the owner |
| F0 | real CLI: `build check export deploy dev log` + `info translate cinema fmbe refs scaffold debug`; esbuild bundling, source maps, real datagen | IMPLEMENTED |
| F1 | multi-mod dev mode: watch a mods folder, compile only changed files, mirror to Bedrock dev packs as FOLDERS [ask #23g, #69f] | IMPLEMENTED |
| G | resource-pack-only mods for texture-pack makers [ask #23h] | IMPLEMENTED |
| H / H1 | CLI conventions: git-like subcommands, plain text, exit codes, `--json` | IMPLEMENTED |
| I | package registry/client: Modrinth + CurseForge + own site (Cloudflare/InfinityHost, SQLite), auto-download dependencies, upload from the terminal, per-addon license, both uncompiled-OpenRock and mcaddon/mcpack [ask #24] | PLANNED (no code) |
| J | migrate OpenChara + CW onto OpenRock (plan: `openchara-cw-migration-plan.md`) | Phases 1-4, 6 DONE; **Phase 5 (adopt new libs in OpenChara/CW) deliberately NOT done** (persisted formats differ). Cutover of legacy build retired |
| K | `@openrock/runtime-addon`: shared in-game add-on every OpenRock mod uses: common data/assets, texture overrides, an "Add-ons" button in the Esc menu opening a runtime config menu, OP or password gate [ask #29] | PARTIAL: hybrid-library infrastructure done; the runtime add-on itself NOT built. `tools/lib/genNavSlots.js` is its nav-slot generator |
| L | gameplay-support libs: formation, perception, terrain, route-analysis, entity-safety, scan-scheduler, molang-safe, pathfinding; L Part 2 = nav-slot generator | IMPLEMENTED (BDS-verified for pathfinding per comments; UNV in game) |
| M0-M6 | Crystal Manifest-Entity (`*.entity.tsx`), lint, Block (`*.block.tsx`), Item (`*.item.tsx`), asset co-location | IMPLEMENTED. M6 PARTIAL: entities only; blocks/items/embedded `.geo.json` "next" |
| N | `@openrock/*` libraries importable and tree-shakeable from mods (Crystal JS) | IMPLEMENTED (BDS-verified) |
| O | Crystal Manifest (`*.manifest.tsx`) compiles to pack manifests with every field [ask #69e] | IMPLEMENTED |
| P | multi-frontend compiler contract (a second frontend: GDScript-like language and Kotlin) [ask #55, #66, #69b] | DOC ONLY (`multi-frontend.md`); no second frontend |
| Q / Q1-Q6 | automatic Bedrock Dedicated Server smoke test; auto-install BDS (sha256); spawn every entity, place every block, use every item and parse the content log; incremental builds + devCache | IMPLEMENTED; Windows only, Linux path never run. Q2 never defined |

### Crystal DSLs (docs/crystal.md)
Core lexer/errors/text/refs (IMPLEMENTED), Entity, Item, Block, Manifest (IMPLEMENTED), **Cinema** `*.cinema` (IMPLEMENTED; runtime UNV), **FMBE** `*.fmbe` (IMPLEMENTED; look UNV), Crystal JS (IMPLEMENTED), Localization (IMPLEMENTED), VS Code grammar (generated). **`.dialogue` text DSL: NOT BUILT** (PLANNED).
Owner's DSL rules [ask #66-69]: DSL must make incorrect entities impossible to compile, warn about invisible entities/textures at build time, be human-readable, use OpenRock libraries natively; compile-time checks so in-game errors are near zero.

### Owner asks on the platform still open
- Winget-installable terminal tool; GUI "very late"; Windows/Linux/macOS, Android TBD [#23i, #24] PLANNED.
- Cross-mod/library compatibility "like Fabric/NeoForge" [#23a] PARTIAL (resolver done; no manager/registry).
- Data system selects MCLite via HTTP or local SQLite, owner-chosen [#23e] PLANNED (see MCLite).
- **Java side**: a Java mod (Fabric first, then NeoForge/Spigot/Bukkit) for GeyserMC servers: (1) native server folder + comms so Geyser servers load Bedrock add-ons and clients download them; (2) convert/compile Fabric mods (entities, blocks, textures first; scripts "very lategame") into OpenRock mods; "OpenRock-fabric" = fork of Rainbow + OpenRock CLI [#56-58] PLANNED, not started.
- Replace/avoid reinventing esbuild if something better covers scripts, Kotlin and the GDScript-like language [#73] open.
- Licensing chosen deliberately [#23j] DONE (MPL-2.0 for OpenRock).

---

## 2. OpenRock libraries (41, `libs/*`, repo `OpenRock-<Name>`)

Implemented (20): capabilities, cinema, compat, config, datagen, entity-safety, events, fmbe, formation, i18n, inventory-serialization, localization, molang-safe, networking, pathfinding, perception, permissions, registries, route-analysis, scan-scheduler, terrain. (Cinema + FMBE + Localization are the owner's cutscene/display/translation stack.)

Logic done, **not wired in any game** (8, implemented this session, pure and tested, each with README):
| Lib | API | Tests |
|---|---|---|
| dialogue | `startDialogue`, `chooseDialogue`, `view`, `endDialogue`, `validateDialogue`, `registerCondition/Action`; tree `{id,start,nodes:{speaker,text,do,next,choices[{text,to,if,do}]}}`. **No `.dialogue` parser.** | 9 |
| quests | `defineQuest`, `registerObjectiveType/RewardType`, `start`, `progress`, `stateOf`; rewards grant once | 8 |
| abilities | meters, `registerAbility(id,{cooldown,cost,onActivate})`, `activate` -> ok/cooldown/resource/refused, injected ticks | 8 |
| relations | `defineTrack`, `get`, `levelOf`, `adjust`, `partnersOf`; unordered pairs | 8 |
| progression | curves, values, `grant`, node unlock graph, formulas, `recompute` | 7 |
| teams | create/destroy, `addMember` (cycle + rules), `membersOf({deep})`, `isAlly`, captains, join/leave hooks | 8 |
| counters | sharded counters, size report, `flush`, 32KB oversize hold-back | 6 |
| saves | A/B slot write-verify-flip, checksum, recover, soft-delete/restore | 9 |
Note: names differ from the Haiku plan's stub signatures; decide whether to reconcile. OpenChara still uses its OWN implementations of these concerns (Phase 5 not done).

Stubs (12, throw "not implemented"; the owner decides which get built): audio, behavior (behavior trees/utility AI), debug, economy, fx, help, input, loot, notify, schedule, test, waypoints. Haiku plan holds each API.

---

## 3. MinUI (`vendor/minui`, repo MinUI)

Owner asks: full-featured declarative UI "as robust and declarative as possible, work for ANYTHING"; research and merge bedrock-core/ui, EasyUIBuilder, mcbejsonuimasterAI (credited); full TypeScript; keyframe animation with easing (Catmull, bounce...); "our researched findings on JSON UI (horse screen, forms) are a priority and signature part of MinUI".

| Feature | Status |
|---|---|
| HTML/CSS-like `.ui.html/.ui.css` language, vars, `switch/case`, `tabs`, `each/if`, templates, expressions | IMPLEMENTED |
| Compiler to JSON UI + forms as transport (`collection_index` buttons) | IMPLEMENTED; forms verified per README |
| TypeScript/JSX authoring (`*.screen.tsx`, real `tsc`) | IMPLEMENTED |
| Animation: CSS sugar, `<animate>`, `<keyframes>`, cubic-bezier, Catmull-Rom | IMPLEMENTED |
| Tabs that do not slide/flicker (toggle-based) | IMPLEMENTED ("Beautiful") |
| Container screens: `<Inventory>` (stacks) and `<Equipment>` (single, allowed items) natives; three-section layout; ~500-slot ceiling lifted via collection index | IMPLEMENTED (`runtimeVerified:false` contracts). Section-C cap past 9 slots not documented as a compiler error: PENDING |
| Slot buttons (marker items in inventory slots, framed via `vanillaPatch`) | PARTIAL, UNV; latest fix unconfirmed |
| `vanillaPatch` (edit any vanilla screen) | PARTIAL: only `insert_back` proven |
| JSON-UI linter (build-time; e.g. buttons outside boxes) | IMPLEMENTED |
| Control items (locked hotbar loadouts) | IMPLEMENTED |
| Per-player i18n, portraits cut from skins, grid layout | IMPLEMENTED |
| **HUD** (`<hud>`, fast HUD `<float>/<box>` for a moving cursor/rectangle) | IMPLEMENTED in code; **DOES NOT RENDER IN GAME** [owner confirmed "I see it" for probe labels earlier, then reported HUD not working]; blocks RTS cursor sprite, toasts, cutscene letterbox |
| Real `<button>` in the horse screen that fires | **PENDING** (button renders, does not fire; owner's last container request: villager-style button as a MinUI native) |
| Button in the vanilla inventory / chest screen | **DEAD-END** (closed enum, no script hook) |
| `cache_screen` / `load_screen_immediately` | DEAD-END (unknown properties) |
| Persistent left character panel on every profile tab | PENDING/UNKNOWN (reverted once) |
| 3D render of the actual character (armor, held items) in the profile | PENDING ("maybe via the HORSE render") |
| Preview compiler bundled with OpenChara | PLANNED (later) |
| Note: MinUI is "early, single-consumer"; upstream HEAD `25caa97` is ahead of the pin | |

---

## 4. MCLite (`vendor/mclite`, repo MCLite)

Owner asks: "full proper atomic database, everything a database needs"; port as many SQLite features as possible; credit SQLite and Fedora Silverblue OSTree (A/B naming); compatibility is OpenRock's job.
IMPLEMENTED (offline tests only, UNV): A/B slot records, checksummed mirror, chunked records (parts first, manifest last), `perOwnerIndex`, `idRegistry`, pair store, counters, query, fulltext, vacuum, attach, transfer, maintenance, `deleteRecord`.
PLANNED: SQLite/HTTP adapter chosen by the server owner (blocked: Bedrock property access is synchronous); detect an HTTP server.

---

## 5. OpenChara engine (`@openchara/core`)

All of this is coded and wired in `start.js`; **UNV** unless a test is named. About 70% of runtime has no unit tests.

### 5.1 Character database [ask #7-17] IMPLEMENTED
Characters are data, not entities: A/B rollback slots, world-scoped checksummed mirror, copy-validate-commit writes, schema migrations, integrity scan/repair on join, soft-delete trash, export/import backup strings (`CWX1`), ownership transfer, per-character UUID, nickname with collision re-prompt, per-player index. Record "self-righting, impossible to lose a waifu", RAID-like backups.
Counters track "literally anything" (kills per mob, crops, blocks mined per type; open category -> subject -> count, sharded). Bonds between characters. Eidolons/constellations (cost items per level). Relationship tracks (combat, friendship, love). Quests with a shared condition registry (counterThreshold, recordValue, custom + project-registered onKill, onDamageDealt, onTimeInCombat, relationshipLevel...). Ultimates with different charge conditions. Test-harness commands accept nicknames (with spaces) and list all characters.

### 5.2 Characters in the world IMPLEMENTED
Manifest/recall/teleport; duplicate-avatar self-cleanup; follow across dimensions (despawn + respawn from the database; deferred then built); soul tokens (use = manifest that specific character); **knockout instead of death** (`shouldKnockOut`, tested); gear snapshots; stat-tracking flush to quests.

### 5.3 Squads and tactical AI IMPLEMENTED (UNV, untested)
Squads: max 5 squads x 10 members per player; army hierarchy; captain/commander mechanic RESERVED/PARTIAL (no commander by default, owner rule). Orders follow/stay/wander/home. Real native pathfinding to any coordinate via a pool of 10,000 `follow_mob` component groups + anchor entity (ladder routing is a known limitation). Terrain-aware formations (slot descriptors with tolerance, not coordinates). Perception: line of sight, decaying threat memory, blind spots (PARTIAL: single-tier, active/idle/dormant scan tiering not built). Coordination: target saturation, posture (PARTIAL: cooldown-weighted half is a no-op). Choke points + room safety + escape-route analysis (PARTIAL: choke points "a design proposal, not proven"). CQB playbooks: breach stack, room-clear cross, slice the pie (+ auto-triggers, OFF by default). Hunting: cut off escape routes then tag the prey. Army: cluster hostiles, split squads, double envelopment, `envelopTarget`. Open issue: follow order still leaves some squads wandering (reported once).

### 5.4 Looks, forms, species IMPLEMENTED (pure parts tested)
One entity for everyone; `index` -> texture/geometry/rig. Skins + `skinRules` (~30 builtin conditions: time, weather, wet, health, biome, date, random; project-extensible), random variation, overlays (wetness, dirt, damage), **forms** (named combat identities with class/skin/weapons/tactics; squad AI picks the form; weapon swap = form swap). Owner asks [#77]: skin selection "much more fully featured than AC": day/night, wetness, random variants, health- or dirt-based, combat form chosen by squad AI. Build-time validation names the file/field. **Launch balance** enforced at build (no class outside a shared stat band; HP on the real 40 scale).

### 5.5 RTS command mode [ask #1 of current session; ask #30, #34-35] IMPLEMENTED logic, UNV
Entry: look straight up + double-sneak (owner's invoke), Codex, `/cw:rts`. Body stays in place (body double + verified inventory copy + serialized backup; every exit path restores: item, relog, respawn, death, dimension change, `/reload`). Cursor = look direction mapped to screen (pitch -90..90 to height; yaw relative to entry to width, wraps). Selection: two-click box (original) and **hold-to-drag** (new: Select item `itemStartUse`/`itemReleaseUse`; tap falls back to two-click; release ADDS to the active selection); sneak + use clears; tap on own character toggles. Orders (move, attack/hunt, surround, summon-here, formations) act only on the selection. Per-action cursor particle FX; ring highlights on hovered/selected characters and squads; ground rectangle.
Still open from the owner's spec: **HUD cursor sprite via MinUI HUD** (coded, rule `rtsHudCursor` default true; blocked by the HUD rendering bug; spike `hud`); true left-click hold is impossible in Bedrock; drag across the wrap seam; touchscreen hold unverified (spike `hold`).
Older asks: A/D inverted and "alternate #" stuck in top-down [#30], control items live on the PACK side (PATCHES) with MinUI helpers [#34] IMPLEMENTED.

### 5.6 Build mode [ask #2 of current session] PARTIAL
Owner's spec (truncated in the record): camera-only first; take the camera off the player, spawn a dummy body, store original facing; FREE CAM with full WASD, look = player facing copied to the camera, up/down flight; hotbar + inventory saved then replaced with tools; ghost/fake blocks via display entities (bedrock wiki). **The rest of the message ("How this will work is some...") is lost: ask the owner.**
Built: free-fly camera, selection tools (rect, circle, sphere, extend +/-, mine, build, erase, input/output chest markers, save) -> **schematic**; schematic store on MCLite (A/B header, chunked body, per-owner index, lifecycle active/archived/trashed/purge); ghost blocks as real entities with per-face textures from a generated block table (~1,300 blocks), red overlay for mine cells, **FMBE** fox display fallback for modded blocks, particles for overflow; chunk anchor to keep the camera's chunks loaded; control bar (pages, menu, inventory-marker buttons).
NOT built: **waifus executing schematics** (build/mine/use chests); ghost-look calibration (UNV); translucency honouring unknown; scroll-wheel extend (spike `scroll`).

### 5.7 Cinema (story/cutscenes) IMPLEMENTED, UNV [owner priority: "story and cutscene CODE"]
`startCinema()`: Crystal Cinema timelines + FMBE scenes, seen markers/flags per player (MCLite), hold-jump or `/scriptevent` skip, relative coordinates, cast binding for auto-cutscenes, optional UI hooks (letterbox, screen overlay, speech). Spikes S1-S5 (section 8 of HANDOFF) need the owner.
PLANNED: dialogue + quests wired into story; more cutscenes (CW has 2); `.dialogue` DSL.

### 5.8 Control bars IMPLEMENTED (logic tested; binding UNV)
`defineControlBar` shared by RTS and Build: use / sneak-use alternate, pages, menu screen, inventory-marker buttons.

### 5.9 Combat PENDING [owner priority: "combat CODE"]
Exists: knockout, stat tracking, squad AI, forms/weapons, damage events. Missing: combat formulas, ability use, skills, ultimates in play. Needs the owner's scope. (OpenRock `abilities`/`progression`/`teams` libs are the intended building blocks.)

### 5.10 Animation, face and talk PARTIAL
Face kit (blink/mouth/eyes/brows planes fitting any 8x8x8 head, 57 of 62 AC geometries unchanged), palette from skin, lip-sync (audio -> mouth frames, CLI via ffmpeg) all IMPLEMENTED and tested; rendering UNV. PLANNED: expression library import, Actions & Stuff catalog + retargeting, controller compiler, importers, wiring rig `animate` lists into client animations, walk/sit/sleep/swim, physics (hair, accessories, jiggle) [owner #99, #103]. Research: `claude-waifus/docs/ANIMATION-RESEARCH.md` (AC: 70 animations; Actions & Stuff: 2,622; Villager News: face/mouth/blink, 2,259 lip-sync tracks).

### 5.11 UI built in OpenChara/CW [ask #28] IMPLEMENTED, UNV
Entry points: Waifu Codex item, interact with a waifu, `/cw:codex`, double-tap sneak looking up. HUD: squad bar, quest tracker, target/threat panel, toasts (each toggleable per player). Screens: settings/language, home, roster, tabbed profile, squads + army, trash/backups/DB tools, animated summon reveal, quest detail. Languages: English, Japanese, Chinese (Simplified), Spanish, Filipino, Nahuatl ("Aztec"), hieroglyphs (code font); others later; HSR/Genshin-style look; per-player override. The old Codex was to be removed once replaced.
PENDING: skill tree **system** [#48]: RPG/Payday-2 style, three categories (Combat, Miscellaneous, Character), big scrollable grid. Only a placeholder list exists; trees themselves are a later balancing job.

---

## 6. Claude Waifus (CW) content

| Item | Status |
|---|---|
| 866 characters: 445 imported from AC (all with textures, glow, rig, body scale, night/water skins + rules, legacy AC type) + 421 skin-sourced (Genshin/HSR/ZZZ/WuWa/others + validated waifu-dataset/AniList sets) | IMPLEMENTED |
| Per-character data: series (570), height/weight/gender/wiki info, real portraits (112 illustrations; **124 still on skin heads**) | PARTIAL. Owner: "ALL info filled in for ALL characters... NO portraits left as Minecraft faces" [#110, #113] |
| Model scale from height (height/170, clamped 0.6-1.4) | IMPLEMENTED; in-game proportion check PENDING |
| Classes | `generalist` (everyone) and `march7_hunt` only. **Do not invent classes.** Skill trees empty; XP curve `100*level` is a placeholder |
| March 7th forms (hunt: sword, melee; preservation: bow) | PARTIAL: data + logic; no hunt/preservation textures |
| Quests (3): `first_steps`, `baptism_by_fire`, `march7_awakening`; rewards cutsceneUnlock, skillPoints, rank, eidolonLevel | IMPLEMENTED (tiny) |
| Spawn eggs: 866 generated, 4 flowers + blocks recipes (distinct); icons from portrait art ("spawn eggs in AC had character textures. Maintain them") | IMPLEMENTED; recipe design never approved by the owner |
| **Summoning scroll** (paper + diamond + amethyst + gold ore; opens the summon picker) | IMPLEMENTED |
| Gifts: right-click your character holding an item; value table; favourites x3; first 5 gifts/day full value | IMPLEMENTED; **`favoriteGifts` set only for March 7th (865 PENDING, owner paused: "I'll give instructions on personal gifts some other time")** |
| Progression: levels (max 80), eidolons (max 6), stat derivation, relationship-level condition | PARTIAL |
| Tracking: XP/bond growth, bond radius 16, friendship radius 8, 5 s flush | IMPLEMENTED |
| UI: 14 screens + HUDs, 7 locales (non-English ~14% translated) | IMPLEMENTED / PARTIAL |
| Cinema: `first_meeting` (auto, once per player on first summon), `showcase`; FMBE `shrine` | IMPLEMENTED, UNV |
| `cw:migration_charm`: right-click a live `ac:` entity converts it into a CW record | IMPLEMENTED, needs in-game check |
| waterNight skins guessed for ann, cc, edelgard, tartaglia, zerotwo | PENDING review |
| Phase-0 spikes still imported by `main.js` (5) and 2 test entities | cleanup before release |
| AC import tooling `tools/ac-import` (status/plan/write/queue) | IMPLEMENTED |
| Skin finder pipeline (~107k indexed skins, tiers, validation) | IMPLEMENTED; vision tagger over unlabeled sets PLANNED |
| Info/portrait tools (`character_info.py`, `fill_*`) | IMPLEMENTED; estimates must be flagged, never invented |

### Character queue (additions the owner asked for)
Paused by the owner until they return with waifu content, but these are in the roadmap:
1. **Kawaii Team Leader** (owner asked 2026-12-08): Fortnite character; skin "Kawaii Team Leader Super Style | Minecraft Skin" (link `https://share.google/Kj6n7x0O91ya0juep`; source site unconfirmed). The next session must research her (real identity/name within Fortnite, franchise "Fortnite", gender, height/weight, wiki info, a real portrait illustration, favourite gifts) and add her like any skin-sourced character: unique permanent `index` appended to `migration/ac-index-lock.json`, `class: generalist`, no special stats, portrait art not a skin head, all info fields filled with sources. Western IPs are explicitly allowed.
2. Gacha-game roster: "681 characters is so small": Genshin Impact, Honkai Star Rail, ZZZ, Wuthering Waves, Azur Lane and all gacha games ("at least 80% have Minecraft skins"): Himeko, Castorice, Chisa, Ellen Joe, etc. [#106] PARTIAL (180+5 added; verify coverage).
3. Owner target "~5000 characters out of anime/manga waifus or Mudae"; sources: mywaifulist.moe, thewaifuproject dataset, mudae.net (Cloudflare-blocked), AniList, wikis. Husbandos allowed. PARTIAL (866 now).
4. Skin corrections [#107-109]: Kaguya-sama skin "completely incorrect"; Armin (Attack on Titan) wrong, "need better eyes"; revert Atsuko Kagari to the previous skin; "some of the skins you have are completely incorrect": audit.
5. AC models with extra hair/accessories/hats/breasts must carry over [#99] PENDING (rigs imported; physics/animation not).
6. Per-character egg recipes + favoriteGifts + waterNight review (above).

---

## 7. Process asks (how the owner wants work done)

Plan files first for big work; Haiku does boilerplate from `haiku-implementation-plan.md` (cinema CLI/verbs/lint/ops/runtime, localization providers, 20 library scaffolds: DONE); stop and ask only for real design questions; "I want to see SIGNIFICANT progress when I come back"; keep the compiled `.entity-dsl-dist` tracked; run the migration charm test; handoffs for cheaper models end each plan.

---

## 8. Quick status matrix by owner priority

| Owner priority | Where it is |
|---|---|
| Claude Waifus content | 866 characters; paused for new additions; skill trees/classes/gifts/animation PENDING |
| Story + cutscene code | Cinema runtime + 2 cutscenes IMPLEMENTED UNV; dialogue/quest libs logic-done, not wired; `.dialogue` DSL PLANNED |
| RTS | logic + drag-select IMPLEMENTED; HUD cursor blocked by MinUI HUD bug; all UNV |
| Combat code | PENDING (needs owner scope) |
| Build mode | camera + ghosts + schematics IMPLEMENTED UNV; waifu execution PLANNED; owner spec truncated |
| OpenRock completeness | tracks done except K runtime add-on, I registry, C2 stage 2, Java/Geyser side |

---

## 9. Suggested order for the next session

1. Set up the environment (HANDOFF section 3) and confirm all tests are green.
2. Ask the owner for: the rest of the build-mode spec, combat scope, the lost master plan files, and approval of egg recipes.
3. Fix or diagnose the MinUI HUD (needs the owner's probe labels) to unblock the RTS cursor and cutscene letterbox.
4. Add the two unchained tests to OpenChara's chain; add tests for the untested runtime (data layer first).
5. Story: write the `.dialogue` parser; wire dialogue/quests/relations into CW behind adapters without changing persisted formats (Phase 5 plan).
6. Waifu building from schematics (after the spec).
7. Combat design with the owner; then classes, skill-tree system, abilities.
8. Animation wiring (rig `animate` -> client animations; blink/mouth first).
9. Character queue (Kawaii Team Leader first) when the owner lifts the pause.
10. Release prerequisites: licensing/credits, remove spikes, translations.

---

## 10. In-game verification list (nothing below is confirmed)

HUD render; RTS cursor and drag-select; touchscreen hold; chunk anchor; camera session exits restore inventory; ghost blocks (textures, tint, alpha, FMBE look); schematic lifecycle; control bars and inventory marker buttons; squads/formations/perception/playbooks/hunt/army; knockout; cinema (skip while input locked, free camera); migration charm; slot-button frames; horse-screen container; pack-load error; gifts; summon reveal; every screen on PC, mobile and controller.

---

## 11. What could not be recovered from the chats

- The earliest session (2026-09-11 to 09-15, Anime Characters V1 and the CW plan) was read in full, but messages over ~330 characters were truncated in places and statuses are inferred from the owner's later replies.
- Owner requests between 2026-09-15 and 2026-09-23 and before 2026-09-26 17:40 in the MinUI fork are only known through continuation summaries.
- The session history of the AC-to-CW port before 2026-10-11 23:10 is known only from a summary (items about rigs, looks and forms conceived earlier).
- The build-mode message in the latest session is truncated at the source.
- The three master planning documents named in HANDOFF section 9 are not available.
If any of these matter, ask the owner for the missing text rather than guessing.

---

## 12. Origin story and heritage: Anime Characters (AC) V1 -> what CW must keep

Sept 11-15 2026 the work was on **Anime Characters 10.0.10 ("AC", V1)**: one entity per waifu, built by the owner's team. The owner then designed a standalone **V2 = Claude Waifus** (`cw:`; "credits the original for the waifu list and skins"; private) and restored AC to its original state as V1 with only a Migrate path added. Everything below was asked for AC; **status = what CW/OpenChara has today**. The owner expects a CW that equals or beats AC; treat unported items as the combat/story/system backlog.

Working agreements from that period: use git for every rollback ("never edit manually without git"); the owner is the playtester, so follow the plan exactly; supplied images are already the right resolution: rename, do not resize or regenerate; read 1-2 reference characters, not all; emissive textures: the LIGHT-folder texture is the full opaque one and the colour texture has holes where the glow goes ("The dump is right"); AC source lives locally as `Anime Characters [patched]` (Windows) and `...\ORIGINAL` is the untouched copy; "Never remove superseded content".

| AC V1 feature the owner asked for | CW / OpenChara today |
|---|---|
| **"10 Star" tier** above god: Warden-level stats, 250 HP, special names/colour on health bars, sorted to top of menus, unique per world (only one copy), one commander per player, announce placement with a title card; nether-star + obsidian recipes (March, C.C., Enterprise, Miku Nakano) | NOT PORTED. CW has launch-balance (nobody starts powerful), no tiers, no uniqueness rule. PLANNED/ask owner |
| **Characters C.C. (Code Geass), March 7th, Enterprise, Miku Nakano** with custom abilities (March: ice arrows that freeze + burst + dodge-counter + 100-arrow ultimate after 25 dodges; Enterprise: 2-round burst, explosion damage; C.C.: sword + mind powers + Miku's beam) | Characters exist as data (march7 has hunt/preservation forms). **Abilities/ultimates NOT PORTED** (combat code PENDING) |
| Souls and **Revitalizing Mirror**; **Soul Rebate** (track each owner's list; rebate for lost souls; menu; 25% "A demon escapes from the land of souls" message; cooldown on hover) | PARTIAL: soul tokens (`souls.js`), DB trash/restore/integrity cover "never lose a waifu". Mirror and rebate menu NOT PORTED |
| Orders: Follow, Stay, Wander, **Patrol**, **Follow the Leader (commander)**, **Set Home / Go Home and Sit**, order-all, tracker map item with pins, AFK wander timer, whisper messages | PARTIAL: follow/stay/wander/home implemented. Patrol, follow-leader, tracker map, sit NOT PORTED (commander deliberately absent) |
| Chat commands `!kit`, `!stand`, shout/order commands | Never worked in V1 (owner bug). PENDING design; CW uses `/cw:` commands and items |
| Leader menu redesign (active followers on top, order-all, search bar, per-waifu orders) | Replaced by the CW Codex UI (home/roster/profile/squads) |
| **Combat AI**: auto-attack hostile mobs incl. creepers, hoglins, piglins, endermen; PvP toggle; target priority (attacking player > attacking me > aggro > near > lowest HP); rescue the owner; position scorer | PARTIAL: perception, coordination (saturation/posture), hunt, army exist (UNV); the exact AC priority list, PvP toggle and rescue NOT PORTED |
| **Ranged kiting**: keep distance, slide/walk away, side-step; **projectile dodge** (85% slide 1-4 blocks, no wall phasing); planting while shooting; hold-bow animation; face target at head height; sightline checks; per-shot target switching | NOT PORTED (combat code PENDING) |
| Anchor-entity targeting instead of self-hurt knockback | The anchor concept became the navigation slot pool (IMPLEMENTED); targeting anchors NOT PORTED |
| **Inventories**: 10 Stars get a double-chest bag; looting/picking up drops while patrolling; dump items into a chest on command; equip armour/weapons/spear/trident via shift+right-click | PARTIAL: character bag screen (6 gear slots + paged inventory) IMPLEMENTED UNV; looting/chest-dump NOT PORTED (build-mode chest markers are the intended base) |
| Shrink/enlarge via order button (small default; Diane giant; Bowsette) | Replaced by per-character `body.scale` (height-based). Order button NOT PORTED |
| Special status effect **"Six-phased ice"** (frozen shake, blue tint, frost particles) | NOT PORTED |
| Potion effects must apply to mobs and players alike; fixed lag from mirror polling | n/a to CW |
| Class registry (assassin, flanker, healer, buffer...) with per-character cooldowns readable by squad AI; class independent of weapon; wrong-type weapon dropped | PARTIAL: class system + forms exist; classes themselves not designed; cooldown awareness is the no-op half of coordination [ask #76] PENDING |
| RTS camera: freecam 60 Hz (30/60/120 setting), dummy body, command hotbar swapped and restored incl. enchants/names/durability, keep-inventory case, death-entity for logout, recover on rejoin, shift+right-click leader item toggles | IMPLEMENTED in OpenChara (body double, verified inventory copy, serialized backup, every exit path); camera rate setting and "can this run client-side" [#79] unanswered |
| V2 plan: data-first waifus, nickname on first taming, retain stats/gear/inventory/home/squad through death, one live instance per nickname | IMPLEMENTED (database, nickname UI, one-live-copy souls) UNV |
| Migration from AC: right-click an AC waifu with a CW item; read type + owner; add to the player's data; delete the AC entity; spawn the CW one | IMPLEMENTED (`cw:migration_charm`, UNV, needs check) |
| Squad system, **about 25 formations** (circle, line, surround, TESTUDO with healer captain + 9 shielders, CQB), **about 50 micro-playbook entries**, slice-the-pie, room safety, terrain/high ground/balconies/ladders, cut off escape routes before hunting passive mobs, NPC dialogue idea, manual direction of playbook moves for debugging | PARTIAL: formation framework + 3 playbooks (breach, room-clear, slice-the-pie) + hunt + army + devtools harnesses exist; the formation/playbook CATALOGUE is far from 25/50: PENDING content. Terrain/ladders: ladders are a known navigation limitation |
| Navigation via follow_mob anchors; "navigate to coordinate"; navstar/word-spelling tests; 10,000 slots | IMPLEMENTED (BDS/in-game verified per owner: "works like a charm") |
| Storage choice (dynamic properties vs scoreboard) | Decided: dynamic properties via MCLite |

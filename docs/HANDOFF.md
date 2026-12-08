# Project Handoff: OpenRock / OpenChara / Claude Waifus

Read this first, then `docs/openchara-cw-migration-plan.md`, `docs/haiku-implementation-plan.md`, `docs/libraries.md`.
Written at the end of a long session; every item is checked against the repos as of the SHAs below.

## 1. What this project is

- **OpenRock** (`openrock`): Node/CommonJS mod packager + library system for Minecraft Bedrock addons. Manifests: `openrock.mod.json`, `openrock.library.json`. Crystal DSLs (entity, item, block, manifest, cinema, fmbe) compile via real `tsc`. Virtual script modules: `@openrock/virtual/<name>`.
- **OpenChara** (`openchara`, `@openchara/core`): the engine library (RTS camera, build mode, knockout/stats, species, look, lipsync, anim, control bar). Depends on `@minui/core`, `@mclite/core`, `@openrock/fmbe`, `@openrock/cinema`.
- **Claude Waifus / CW** (`claude-waifus`): private content mod. Namespace `cw`, character key `waifu`. The user's priority is "the important part is claude waifus".
- **Libraries** (`openrock/libs/*`, each its own repo and git submodule, `OpenRock-<Name>`): dialogue, quests, abilities, relations, progression, teams, counters, saves (all logic done), plus localization and cinema.
- **Vendor submodules**: `vendor/minui` (pinned `df8ac22`), `vendor/mclite` (pinned `8cb4462`, has `deleteRecord` + chunked API).
- Libraries are general-purpose: mechanisms and registries, never game design. Bedrock APIs are injected through adapters so logic runs in plain Node.

## 2. Repos and remote HEADs (all in sync, nothing uncommitted anywhere)

GitHub owner `codex-alchemist-dev`.

| Repo | HEAD |
|---|---|
| OpenRock | `bf6d9e3` |
| OpenChara | `7b7e863` |
| Claude-Waifus | `f738cf9` |
| OpenRock-Dialogue | `21eb384` |
| OpenRock-Quests | `66859a6` |
| OpenRock-Abilities | `0839b02` |
| OpenRock-Relations | `e8f609c` |
| OpenRock-Progression | `3e16446` |
| OpenRock-Teams | `3400f99` |
| OpenRock-Counters | `4d9a8f5` |
| OpenRock-Saves | `7ed3d2b` |

## 3. Environment recipe (cloud container, disk is ephemeral)

1. Git goes through a proxy: clone shallow, one clone at a time; a 429 means retry once.
2. Submodule pushes need the repo attached with `add_repo` (push access).
3. In `openrock`: `npm ci`, then `git submodule update --init --depth 1`.
4. Sibling symlinks the tests expect: `/home/user/OpenRock`, `OpenChara`, `MinUI` (-> `openrock/vendor/minui`), `MCLite` (-> `openrock/vendor/mclite`).
5. Do NOT leave `vendor/minui` as a symlink in the repo; it shows as a typechange and trips the stop hook. Restore with `git submodule update --init vendor/minui`.
6. `entities/.entity-dsl-dist` is TRACKED in OpenChara and CW. Never `rm -rf` it. Only untracked `home/` junk under it may be deleted.

## 4. Standing rules (from the user and the plan docs)

- Commit after every working unit and push. Do not stop to ask; the user said "Dude stop stopping. Just do it all." and "dont stop until you run out of usage limit".
- Modular code, no giant functions. LF endings, 4-space indent.
- Tests are plain Node, `test(name, fn)` + `assert`; append every new test file to the `package.json` test chain.
- Never substitute easier work. Test before asking the user to test. Ask before extending the engine beyond scope.
- In-game behaviour stays marked UNVERIFIED-IN-GAME until the user confirms.
- NEVER change: namespace `cw`, character key `waifu`, character `index`, rig `index`, pack UUIDs, persisted dynamic-property keys or record formats. `migration/ac-index-lock.json` only grows.
- Boilerplate goes to plan files for Haiku ("leave any boilerplate to a planfile and we'll let haiku do it").

## 5. Everything the user asked for, and its status

### Migration (OpenChara + CW) and repos: DONE
Phases 1-4 and 6 of `docs/openchara-cw-migration-plan.md` are done. Phase 5 (adopting the new libs inside OpenChara/CW) was reviewed and deliberately NOT done because persisted formats differ. Repos, submodules and `OpenRock-*` remotes are all created and pushed.

### Haiku plan: DONE per the visible plan
Track 1 cinema, Track 2 localization, Track 3 library scaffolding are complete. The tail of the plan lists 20 catalog libraries as stubs (teams, dialogue, quests, progression, relations, abilities, counters, saves are now implemented; behavior, schedule, notify, audio, fx, waypoints, economy, loot, input, help, test, debug remain stubs). The plan says the maintainer, not Haiku, decides which get real implementations. "Problems found by Haiku" section: none.

### Feature 1: RTS cam cursor: LOGIC DONE, UNVERIFIED-IN-GAME
User's spec: stop moving the player model with the camera; map look (pitch -90..90, yaw wraps 0..359, cursor wraps) to screen coords; HUD cursor sprite via MinUI-HUD instead of a square particle; per-action particle effects; drag box-select with particle highlight of the area and affected waifus/squads; release adds to the active selection; right-click with the matching item orders only the active selection.
- Math: `engine/scripts/openchara/ui/camera/screenCursor.js` (`lookToScreen`, `screenToRay`, `worldToScreen`).
- Selection: `rtsSelection.js` (added `beginDrag`, `endDrag`, `isDragging`, `DRAG_MIN`); FX `rtsFx.js`; HUD `rtsHud.js` + `rtsHudMath.js`; controller `ui/rts.js` (`rtsSelectPress`, `rtsSelectRelease`).
- CW wiring: `claude-waifus/PATCHES/scripts/rtsControls.js` uses `world.afterEvents.itemStartUse` / `itemReleaseUse` for `cw:rts_select`.
- HUD cursor rule `rtsHudCursor` (fast HUD, default true; BUILD.md also says it stays gated on the `hud` spike S3, so check the actual default in code). Limits: Bedrock exposes hold only for item use, so LEFT-click hold is impossible; the Select item is hold-to-drag (tap works too). Drag across the cursor's u-wrap seam is not handled. The MinUI HUD does not render yet (separate known issue; probe labels sit uncommitted-on-purpose in `MinUI/rp/ui/hud_screen.json`).

### Feature 2: Build mode: CAMERA + GHOSTS + SCHEMATICS BUILT, UNVERIFIED-IN-GAME, USER SPEC TRUNCATED
Your original message is cut off in the saved transcript at "How this will work is some", so the part describing what the build mode should DO beyond the camera is lost. **Ask the user to re-send it.**
What the user said survives: camera-only for now; extract the camera from the player, spawn a dummy body, store original facing; FREE CAM with WASD, look = player facing copied to camera, up/down flight; hotbar + inventory saved then replaced; ghost/fake blocks via display entities per the bedrock wiki.
What already exists (see `openchara/docs/BUILD.md`, the authoritative doc; read it fully):
- Shared safety core `ui/camera/cameraSession.js` (body double, verified inventory copy, serialized backup in a player dynamic property, every exit path restores: exit item, relog, respawn, death, dimension change, `/reload`) and `ui/camera/chunkAnchor.js` (camera chunk loading; rule `cameraChunkMode` anchor|teleport).
- `build/`: `buildMode.js` (free-fly camera), `buildSelection.js`, tools via `buildAction` (rect, circle, sphere, extendPlus/Minus, mine, build, erase, markInput/Output, clearSelection, save), `ghostEntities.js`/`ghostRender.js`/`ghostScene.js` (ghost-block entities with per-face textures, red mine overlay, FMBE display fallback via `@openrock/fmbe`), `schematicStore.js`/`schematicDb.js`/`schematicModel.js` (MCLite-backed, lifecycle active/archived/trashed/purge), `schematicOverlay.js`.
- CW wires hotbar items in `claude-waifus/PATCHES/scripts/buildControls.js`.
- Not done / unverified: how FMBE ghosts LOOK (calibrate with `/scriptevent <ns>:spike fmbe ...`, then set the `ghostFmbe` rule); semi-transparency relies on the translucent material honouring alpha; "No waifu logic yet" (waifus actually building/mining from a schematic is the obvious next layer, but confirm with the user).

### Priorities the user set
Claude waifus first; waifu additions and the favoriteGifts queue and further AC imports are PAUSED (user is waiting on more waifu content). Meanwhile: story and cutscene CODE, RTS, combat CODE, and general systems.

## 6. Libraries implemented this session (pure, each with README + tests in its own repo)

- **dialogue** (9 tests): `startDialogue(tree, ctx)`, `chooseDialogue`, `view`, `endDialogue`, `validateDialogue`, `registerCondition`, `registerAction`. Tree `{id,start,nodes:{n:{speaker,text,do,next,choices:[{text,to,if,do}]}}}`. The `.dialogue` text DSL parser is NOT built.
- **quests** (8): `defineQuest({id,prereqs,objectives,rewards})`, `registerObjectiveType`, `registerRewardType`, `start`, `progress`, `stateOf`. Rewards grant once per subject.
- **abilities** (8): meters (`defineMeter`, `adjustMeter`, `meterValue`), `registerAbility(id,{cooldown,cost,onActivate})`, `activate(subject,id,ctx,now)` -> `{ok}` or `{ok:false,reason:cooldown|resource|refused}`, `cooldownOf`. Time injected as ticks.
- **relations** (8): `defineTrack`, `get`, `levelOf`, `adjust` -> `{value,from,to}`, `partnersOf`. Pairs unordered.
- **progression** (7): `defineCurve`, `defineValue`, `grant`, `defineNode`, `unlock`, `registerFormula`, `recompute`.
- **teams** (8): create/destroy, `addMember` (cycle check + rules), `removeMember`, `membersOf({deep})`, `teamsOf`, `isAlly`, `registerRule`, `onJoin`/`onLeave`, `captainOf`/`setCaptain`.
- **counters** (6): `increment`, `get`, `sizeReport`, `flush(write)`; shards over 32KB are held back and reported `oversized`.
- **saves** (9): `configure({storage,now,graceMs})`, `write` (inactive slot, verify, flip), `read`, `recover`, `softDelete`, `restore`; FNV-1a checksum.

Note: the implementations' APIs differ slightly from the stub signatures in the Haiku plan (for example the plan names `createTeamGraph`, these use module-level registries). `docs/libraries.md` marks them "logic done (not yet wired in-game)". Decide whether to reconcile naming.

## 7. Other fixes made this session (all pushed)

- OpenRock: cinema lint (`screen.hide` must be at/after the show) with a regression test; `fsTree.commonAncestor`; DSL compilers now use `rootDir = commonAncestor(dslDir, __dirname)` and `ignoreDeprecations "6.0"` (TS 5.9.3); `.gitignore` exception `!test/fixtures/gen-mod/build/` plus the `content.js` fixture; buildPipeline tests (collectEntries expectation, plain-submodule skip test); MCLite pin bump.
- OpenChara: `knockout.js` (`shouldKnockOut`), `test/rtsDrag.test.mjs`, `test/knockout.test.mjs`, balance test finds sibling `Claude Waifus` or `claude-waifus`. All 11 test files pass.
- Claude-Waifus: hold-to-drag Select wiring in `rtsControls.js`.

## 8. Known blockers and pre-existing failures

- CW `tests/split-compat.mjs` FAILS here: needs the Windows-only `Anime Characters [patched]` git repo (commit `c5c3ec3`). Not a regression.
- UI lint `collection_index collision` is pre-existing; run with `OPENROCK_UI_LINT=warn`.
- `migration_charm` item was modernised; needs an in-game check.
- Nothing has been verified in-game. All gameplay claims are UNVERIFIED-IN-GAME.
- Cinema in-game spikes S1-S5 (camera lock matrix, fullscreen backgrounds/HD textures, entity animation on arbitrary entities, multi-player sync and distant chunk loading, `attachToEntity` smoothness on `@minecraft/server` 2.6.0) need the user.
- Visual acceptance of any cutscene needs the user.

## 9. Open decisions (ask the user)

1. The rest of the build-mode spec (truncated in the saved transcript).
2. Combat formulas and combat code scope.
3. `.dialogue` DSL syntax (reuse `src/cinemaDsl/lexer.js` style per the plan).
4. How to migrate OpenChara onto the new libs without changing persisted formats (Phase 5).
5. Which of the remaining 12 stub libraries get real implementations.
6. Whether to reconcile new library APIs with the Haiku plan's stub signatures.

## 10. Suggested next steps

1. Re-request the truncated build-mode spec, then extend `build/` (waifus executing schematics is the likely goal; confirm).
2. Fix the MinUI HUD render so the RTS cursor sprite shows (needed for feature 1 visual acceptance).
3. Story and cutscene code: wire `@openrock/cinema` + dialogue + quests into OpenChara behind adapters; write a `.dialogue` parser.
4. Combat code on top of abilities, progression, teams.
5. Phase 5 adoption plan, format-preserving, with migration tests.
6. When the user returns with waifu content: resume AC imports and the favoriteGifts queue using `migration/HAIKU-HANDOFF.md`.

## 11. Pertinent files for the next session

OpenRock
- `docs/HANDOFF.md` (this), `docs/openchara-cw-migration-plan.md`, `docs/haiku-implementation-plan.md`, `docs/libraries.md`, `docs/cinema.md`, `docs/crystal.md`, `docs/fmbe.md`, `docs/multi-frontend.md`
- `src/cinemaDsl/lint.js`, `src/fsTree.js`, `src/{blockDsl,itemDsl,entityDsl,manifestDsl}/*Compiler.js` and `tsconfig.template.json`
- `test/buildPipeline.test.js`, `test/cinemaDsl.test.js`, `test/fixtures/gen-mod/`
- `libs/*` (submodules), `vendor/minui`, `vendor/mclite`

OpenChara
- `engine/scripts/openchara/ui/rts.js`, `ui/camera/{screenCursor,rtsSelection,rtsFx,rtsHud,rtsHudMath}.js`, `knockout.js`, `statTracking.js`, `api.js`, `build/*`
- `docs/{BUILD,CINEMA,CONTROL_BAR,UI,LOOKS,ANIMATION,PATCHES}.md`, `openrock.library.json`, `package.json` (test chain), `test/*.test.mjs`

Claude-Waifus
- `PATCHES/scripts/rtsControls.js`
- `migration/HAIKU-HANDOFF.md`, `migration/AC-IMPORT.md`, `migration/cw-baseline.json`, `migration/ac-index-lock.json`
- `tools/ac-import/cli.js`, `tests/{ui-smoke.mjs,ac-import.test.mjs,split-compat.mjs}`

## 12. Test commands

- OpenRock: `npm test` (full chain, passes, exit 0).
- OpenChara: `npm test` (11 files pass).
- Each lib: `npm test` inside `libs/<name>`.
- CW: `node tests/ui-smoke.mjs`, `node tests/ac-import.test.mjs` pass; `split-compat` fails by environment.

## 13. Caveat on how this handoff was built

The user's messages in the whole transcript are few (migration, repos, "stop stopping", the two-feature request, priorities, "push, wrapping up", this handoff). There is NO separate roadmap file in any repo; the plan documents are the two in `openrock/docs/` plus `openchara/docs/*.md`. If the user has a roadmap elsewhere (earlier AC V2 / CW sessions), it is not in these repos; ask for it.

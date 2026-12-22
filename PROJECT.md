# PROJECT.md: Triggered Chrono

The working guide for this repository: what it is, where things live, how to add things, how to build and check.
For contributors, coding agents and the owner (jerbanpls). The owner's general working rules come first; this file
only adds what is true for this project. Current state and decisions are kept in a handoff outside this repository.

## 1. What the project is
A static recompilation of Chrono Trigger (SNES, 65816) to native C, with an optional HD-2D look. Linux first (AppImage,
Steam Deck and ROG Ally tuned); Windows, Android and Flatpak builds are not published yet. Public repository,
GPL-3.0-or-later. Pre-releases go to GitHub Releases. The player supplies their own headerless 4 MB US 1.0 dump; the
game module is built on their machine from it.

## 2. Where things live
| Folder | What | Notes |
|---|---|---|
| `recomp/` | translator (Python): decoder with static M/X width tracking, C emitter | engine, game-agnostic |
| `runtime/` | CPU, bus, cycle model, interpreter, scheduler, savestates, replay, module loader | engine, game-agnostic |
| `frontend/` | SDL2 app: input, bindings, settings registry, menus, quick menu, overlays, touch, saves | engine, game-agnostic |
| `frontend/hd2d/` | HD-2D renderer and 3D diorama (`scene3d*.c`, `shaders/`) | engine |
| `frontend/packs/` | asset packs: art, music, codecs | engine |
| `game/ct/` | everything about Chrono Trigger: `game.toml` (ROM identity), `funcs.toml`, `unresolved.toml`, `notcode.toml`, `overlays.toml`, hooks, scene and sprite data, ROM-dependent tests, game tools, `PROGRESS.md` | the only game-specific folder |
| `test/` | engine tests on a synthetic ROM generated at build time | |
| `tools/` | checks (`check_dist.py`, `check_agnostic.py`, `check_rom.py`), `build_module.py`, `ct_boot.c`, replay and compare tools | |
| `third_party/` | vendored code (snes cores, ares, imgui, stb, dr_libs, cgltf, fidelityfx, glyphs) | keep notices; list in `THIRD_PARTY.md` |
| `packaging/` | AppImage, Flatpak, Steam, desktop and metainfo files, `check_dist_allow.txt` | |
| `android/`, `cmake/` | Android Gradle project; aarch64 zig toolchain | |
| `rom/` | where a local ROM may sit | git-ignored except `.gitkeep` |
| `build*/`, `shots/`, `out/` | build output and screenshots | git-ignored |

## 3. Shared helpers: use the one that exists
| Need | Use (file and function) |
|---|---|
| A menu option with a `settings.ini` key | `frontend/settings.h`: `settings_register` (menu tab and ini read/write come from the same table) |
| Read or change an option | `settings_find`, `settings_get_value`, `settings_set_value` |
| Input actions and bindings | `frontend/actions.[ch]`, `frontend/bindings.[ch]` |
| Text on screen | `frontend/osd_text.[ch]`, `frontend/hdtext.[ch]` |
| Save files and backups | `frontend/saves.[ch]`; savestates `runtime/savestate.[ch]` |
| Rewind, slow motion, frame step | `frontend/timectl.[ch]` |
| Replays and input scripts | `runtime/replay.[ch]`; `ct_boot --script`, `ct_sdl --record` |
| A game-specific behaviour | a hook in `game/ct/hooks.c` named in `funcs.toml` (`[[extern]]`), never in the engine |

## 4. How to add things
1. An option: register it once at start-up with `settings_register` (frontend options in `frontend/main.c`,
   quality-of-life ones in `frontend/qol.c`). No menu code is needed. Check: `test/test_settings.c`, `test/test_menu.py`.
2. Something only Chrono Trigger needs: put the data or hook in `game/ct/`; the engine only gets a generic mechanism.
   Check: `python3 tools/check_agnostic.py .` stays clean.
3. A newly found function or a data label: `game/ct/funcs.toml` or `game/ct/notcode.toml`; rebuild with the ROM and run
   the ROM tests; refresh the progress chart with `python3 tools/progress_svg.py`.
4. A test: engine tests in `test/` (synthetic ROM, run in CI); ROM tests in `game/ct/test/` (label `rom`, local only).
5. A third-party file: keep its licence and notice, add it to `THIRD_PARTY.md` and `REUSE.toml`; `reuse lint` must pass.

## 5. Project-only rules
- No game data ever: no ROM bytes, extracted art or music, saves, states, recordings, dumps or generated C. Before
  shipping, `tools/check_dist.py PACKAGE --rom ROM` (also looks inside zip, tar and AppImage).
- The engine (`recomp/`, `runtime/`, `frontend/`) knows no game; Chrono Trigger knowledge lives only in `game/ct/`.
- Tests stay honest: never weaken, skip or loosen one to get a green run.
- New files carry an SPDX header (GPL-3.0-or-later); `REUSE.toml` maps the rest; files from the starting project keep
  their MIT notices.
- Gameplay-changing features (savestates, rewind, cheats, patches, speed) are off in RetroAchievements hardcore mode
  (`ROADMAP.md`).
- Line endings: mostly LF; 14 vendored files under `third_party/snes/` and `third_party/glyphs/` are CRLF. Keep each
  file's endings; there is no `.gitattributes`.
- Public text: no personal or computer names, no local network addresses, no ROM text.

## 6. Build and verify
From the repo root. Engine only, no ROM (what CI runs):
```sh
cmake -S . -B build && cmake --build build -j && ctest --test-dir build -LE rom
python3 tools/check_agnostic.py .
pipx run --spec reuse==6.3.0 reuse lint
```
With your own ROM (checked against `game/ct/game.toml` at configure time):
```sh
export CT_ROM=/path/to/your/dump.sfc
cmake -S . -B build && cmake --build build -j && ctest --test-dir build
build/ct_sdl                 # play; --hd2d for the HD-2D look
build/ct_sdl_engine --hd2d   # engine-only: builds the game module from the ROM on first run
```
Debug tree for investigations: `cmake -S . -B build-dbg -DCMAKE_BUILD_TYPE=Debug`.
Done here means: CI green (`ci.yml`: build and `ctest -LE rom`; `port.yml`: agnostic check, reuse lint, `check_dist` on
the packages), the ROM tests pass locally, and for a release `check_dist.py` passes on every file. By hand, a person
still has to play the built AppImage with a controller on the target device and look at the HD-2D view.

## 7. Document map
| File | For |
|---|---|
| `README.md` | what it is, status, build, developer reference |
| `docs/USER-GUIDE.md`, `docs/HANDHELD.md` | players; Steam Deck and ROG Ally |
| `docs/MODULES.md` | engine and game module split, overlays, patches, first run, package checks |
| `docs/HD2D.md`, `docs/SCENE.md`, `docs/VISUAL-DESIGN.md`, `docs/QA-*.md` | renderer, scene data, look and QA rules |
| `docs/ASSET-PACKS.md` | packs |
| `docs/ANDROID.md`, `docs/ANDROID-BUILD.md`, `docs/PACKAGING.md` | other platforms and packages |
| `docs/research/` | research notes (geometry, look, assets, input) |
| `docs/KNOWN-ISSUES.md`, `docs/PROGRESS-LOG.md`, `game/ct/PROGRESS.md` | open problems and progress |
| `ROADMAP.md` | planned features and rules for them |
| `docs/GPL-REWRITE.md`, `THIRD_PARTY.md`, `REUSE.toml`, `CREDITS.md`, `LICENSES/` | licences and credits |

## 8. Open questions
- `ROADMAP.md` still links the starting project's milestone page; whether that link should stay was not decided.
- `.gitignore` lists `?LAUDE.md` and other local session files as git-ignored; whether this `PROJECT.md` should also
  stay local or be public is the owner's call.
- No `.gitattributes`: whether to add one to protect the CRLF files was not decided.
- The recipe for adding an option was read from `frontend/settings.h`, not traced through a full change.

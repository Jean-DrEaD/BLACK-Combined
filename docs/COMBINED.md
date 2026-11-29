# BLACK Combined: continuity guide

Read this first if you are a person or an AI agent picking the project up. It says what this fork is, where things
live, how to add a feature end to end, what is done, what is blocked, and the rules the owner works by.
Update it by **appending** to the Devlog at the bottom (see "Working rules").

## What this is

`Jean-DrEaD/BLACK-Combined` is a fork of `portingpete/Black-2006-Recomp` (native Windows recompilation of BLACK, 2006,
original Xbox; bring your own game files; MIT). On 2026-11-25 the fork was brought level with upstream `main`
(40 commits merged; the only conflicts were the README and a comment, both resolved by keeping this fork's README and
upstream's source). Since then the point of the fork is **to add what upstream does not have**, taking ideas from the
other BLACK projects. It is not meant to stay a mirror.

| Remote / repo | URL | Role |
|---|---|---|
| origin | `github.com/Jean-DrEaD/BLACK-Combined` | this fork |
| upstream | `github.com/portingpete/Black-2006-Recomp` | where `git fetch upstream` + merge brings new work |
| runtime submodule | `third_party/xboxrecomp` | input, video and kernel runtime. Upstream pins `portingpete/xboxrecomp` branch `codex/hold-to-aim`; this fork repoints it to `Jean-DrEaD/xboxrecomp` branch `combined` (see "Status") |

Other projects for the same game, and what may be taken from them:

| Project | License | What you may do |
|---|---|---|
| `portingpete/Black-2006-Recomp` (upstream) | MIT | merge freely |
| `RanggaCasper/Black-Android` (cheats, game speed, filters) | MIT | reuse code, keep the credit |
| `TGP482/BLACK-XBERecomp` (HDR10, MSAA, colour-blind modes, gyro, aim assist, texture dump) | none published, so all rights reserved | **ideas only**; write your own code; never paste theirs. Asking the author for a license is the clean fix |
| `Spark198rus/black-pc` | GPLv2 | **ideas only**; copying code would force the whole fork to GPL |

Memory offsets of the game (same default.xbe as upstream): actor kind `+0xC4` (2 = player), health `+0x2F0`, dying
`+0x384`, invulnerable flag `+0x8F2`, grenades `+0x286` (16 bit), player core pointer at guest `0x002D45D4` (the
player actor is `core + 0x30`).

## Where things live

| You want to change | Look at |
|---|---|
| A setting's value and its saving | `launcher/src/core/Settings.h` (field), `Settings.cpp` (JSON write in `settingsJson`, read with `readField`) |
| What the game is launched with | `launcher/src/core/GameSession.cpp` (`gameEnvironment`, the `RECOMP_*` variables) |
| The row in the settings screens | `launcher/src/app/SettingsFlow.cpp` (`toggle(...)` or a hand-made row; Controls rows near "INVERT MOUSE Y", game rows near "INFINITE AMMO") |
| Texts in other languages | `launcher/assets/translations/{de,es,fr,it,pt-BR}.json`, keyed by the English string. A missing key falls back to English, so a partial translation is safe |
| Gameplay hooks in the recompiled game | `src/recomp_manual.c` and the `src/*.inc` files it includes. A function written by hand with the same name as a game function (`void sub_001E74B0(void)`) replaces the generated one, which is renamed `sub_001E74B0_gen` and called from the wrapper |
| Patching the middle of a generated function | `scripts/generate.py` (`gameplay_tuning_hooks` and friends): exact-text patches with hard failures if the generated code changed. Needs the generated source to write, so it cannot be done blind |
| Mouse, keyboard and pad | `third_party/xboxrecomp/src/input/pc_input.c` (and `.h` for the documented variables) |
| Tests | `launcher/tests/*.cpp` (doctest) |

### Adding a setting end to end (the recipe)

1. `Settings.h`: the field with its default. 2. `Settings.cpp`: write it in `settingsJson`, read it with `readField`
(use a validator for ranges). 3. `GameSession.cpp`: set the `RECOMP_*` variable. 4. `SettingsFlow.cpp`: add the row.
5. Translations in the five JSON files. 6. Tests in `SettingsTests.cpp` and `GameSessionTests.cpp`.
7. The runtime that reads the variable (`src/recomp_manual.c`, or `pc_input.c` in the submodule).
8. A line under "Unreleased" in `CHANGELOG.md`.

## How to test

* **Launcher logic runs on Linux without any game files.** Needs the `doctest`, `json`, `glm`, `imgui`, `glfw`, `spdlog`,
  `walnut` and `vulkan-headers` submodules (`git submodule update --init launcher/vendor/...`). The core tests:
  `g++ -std=c++20 -w -Ilauncher/src -Ilauncher/vendor/doctest -Ilauncher/vendor/json/include -Ilauncher/tests launcher/src/core/*.cpp launcher/tests/SettingsTests.cpp launcher/tests/GameSessionTests.cpp launcher/tests/TestMain.cpp -o t -lpthread && ./t`.
  The UI code can be syntax-checked with `-fsyntax-only` and the same includes plus `-Ilauncher/vendor/imgui -Ilauncher/vendor/glm -Ilauncher/vendor/spdlog/include -Ilauncher/vendor/walnut/Walnut/Source -Ilauncher/vendor/glfw/include -Ilauncher/vendor/vulkan-headers/include`.
* **The runtime cannot be run here.** It needs Windows, the toolchain and a legally dumped disc. Small pure functions
  (such as the stick dead zone) can be copied into a test harness and compiled with `gcc`.
* **Every runtime feature must still be checked in the game by the owner.** Look for the log line it prints
  (for grenades: `[BLACK] infinite grenades runtime toggle: on`).

## Status

| Batch | Content | State |
|---|---|---|
| Merge | upstream `main` (40 commits) into the fork | done, `main` |
| 1a Controls | INVERT MOUSE X, VERTICAL SENSITIVITY, CONTROLLER DEADZONE. Launcher: done, tested on Linux. Runtime: `xboxrecomp` `pc_input.c` | launcher applied on `feature/lote1-controles`; runtime patch waits for the submodule repoint and an in-game test |
| 1b Grenades | INFINITE GRENADES (`sub_001E8830` wrapper in `src/recomp_manual.c`; logic verified with a fake-memory harness) | written, needs an in-game test |
| 1c Cheats | RAPID FIRE, NO RECOIL | **blocked**: Black-Android hooks the middle of the weapon update (`1EEFD0`) and the recoil decay; here that needs exact-text patches in `scripts/generate.py`, which need the generated `recomp_*.c` of the owner's machine |
| 2 | configurable AIM ASSIST, COLOUR-BLIND modes | not started |
| 3 | texture dump, MSAA, gyro | not started |
| 4 | HDR10 | not started. The owner has no HDR monitor: ship it off by default, mark it untested, ask for tester reports after release |

What upstream already has (do not redo): infinite ammo and health, silver weapons, game clock, invert Y, SSAA, DLSS,
ray tracing, hold to aim, free camera, save editor, split screen, HD texture map.

## Working rules of the owner

* The owner is Brazilian, writes in Portuguese and **does not program**. Never ask to edit a file by hand: send complete
  commands that can be pasted as they are, or patch files (`git format-patch`) with the command that applies them.
* PowerShell blocks go inside `& { ... }`, with no `return` to stop (use `if/else`). In Windows Sandbox, one line per command.
* Devlogs are **append only**: never rewrite one. Add at the end with `Add-Content` and first copy the file with the date
  and time in its name.
* Git identity for commits: `Jean-DrEaD <noreply@users.noreply.github.com>`. The sandbox AI cannot push; the owner
  pushes from `C:\BLACK-Combined-merge`.
* Be honest about what was tested and what was not.

## Devlog (append only, newest last)

* 2026-11-25: fork compared with upstream (upstream 40 commits ahead, 4 behind). Merge branch `merge-upstream-20261125` created and fast-forwarded into `main`. README conflict resolved keeping the fork's README.
* 2026-11-29: batch 1a (controls) launcher side written and tested; runtime side in `xboxrecomp` `pc_input.c`. Batch 1b grenades written. This guide created.

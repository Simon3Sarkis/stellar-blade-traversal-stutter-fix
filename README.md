# Stellar Blade - Shader & Traversal Stutter Fix

**Based on [Ishimura Patch](https://github.com/lukeman3000/ishimura-patch) by lukeman3000.**
This is a separate fork (its engine is called Glidepath), not Ishimura Patch and not an
official version of it. See [LICENSE](LICENSE) - Ishimura Patch's license, included
unchanged as it requires.

Unofficial fan-made fix. Not affiliated with or endorsed by SHIFT UP, Sony Interactive
Entertainment or Epic Games.

Reduces the stutter in Stellar Blade (PC, DirectX 12, Unreal Engine 4): the shader compile
hitches - from the first launch, by building the game's shaders ahead of time - and part of
the hitching when the game creates hundreds of new GPU resources in one frame as it streams
in an area.

## Results (RTX 4090, Ryzen 9 9950X3D, one PC)

- **0.5.2, cold first boot** (driver shader cache emptied, nothing recorded): 25,321 of the
  25,361 shaders the recipe file lists were found in the game's memory and 15,266 pipelines
  built ahead of the game; the rest the game built itself during its first loading. After
  that loading, no frame had a shader compile in it. Opening the pause menu and changing
  outfits caused no slowdown.
- **First session, cold** (driver shader cache emptied, nothing recorded): the game asked
  for about 25,300 shader pipelines; 10,306 of those needed mid-play got a stand-in and
  were compiled in the background, all ready within 0.4 s. Apart from loading, no hitch
  came from a shader compile.
- **From the second session** (the first session's shaders preloaded): all 24,196 recorded
  pipelines were ready before the game asked for them. After loading in: one 326 ms
  frame, then 30 seconds with no frame over 8.6 ms.
- 755 of 759 render targets and depth buffers came from the fix's memory pool instead of
  each being a separate request to Windows.

What's left (see "Known limits") is mostly the game's own work, not shaders.

Tested on one PC so far. Reports from other hardware are welcome - attach `glidepath.log`.

## Two downloads

- **Full** (`stellar-blade-stutter-fix`): everything described below - the memory fix, render
  targets pooled, shaders recorded, preloaded and built ahead, engine settings.
- **Traversal only** (`stellar-blade-traversal-only`): just the GPU memory fix from Ishimura
  Patch (the Dead Space remake fix), with everything Glidepath adds switched off. Same DLL,
  different `glidepath.ini` (`profiles/StellarBlade-TraversalOnly.ini`). Use it if the full
  version gives you trouble - some players report GPU usage stuck at 100% and low fps after
  the pause menu, which is not reproduced or explained yet - or if you only want the
  traversal fix. Its README.txt says how to switch over from the full version.

## Install

1. Download the latest release.
2. Copy `version.dll`, `glidepath.ini` and `glidepath_recipes.bin` into
   `StellarBlade\SB\Binaries\Win64\` (the folder with `SB-Win64-Shipping.exe`).
3. Play. `glidepath.log` in the same folder shows what was applied.

**Updating from 0.5.1:** delete the old `winmm.dll` of this fix first (0.5.1 was a
`winmm.dll`). Two different versions of the fix in one folder would both run.

**With CPS or another mod that is a `winmm.dll`:** keep theirs - this fix is a
`version.dll` now. The same file also works as `winmm.dll`, `dinput8.dll` or `dxgi.dll` if
`version.dll` is taken; only the first copy the game loads runs.

The first launch's loading takes longer than later ones: the game builds thousands of
shader pipelines there.

**Uninstall:** delete `version.dll`, `glidepath.ini`, `glidepath_recipes.bin` and
`glidepath_pipelines.bin` from that folder. If `%LOCALAPPDATA%\SB\Saved\Config\WindowsNoEditor\Engine.ini` has a block ending in
`; --- end of Glidepath's settings ---`, delete that block.

Remove other stutter fixes first: SCSKiller installs a `d3d12.dll` in the same folder and
also holds pipelines - two tools doing that at once isn't tested.

## Two options

- **`glidepath.ini` - Option B (the default): stand-in pipelines.** When the game needs a
  graphics pipeline that hasn't been built on your PC yet, it gets a stand-in at once and
  the real one compiles in the background; what it draws appears a few frames late the
  first time, instead of the frame stalling. Compute pipelines are never stood in for.
- **`Option A\glidepath.ini` - Option A: no stand-ins.** If you see anything wrong on
  screen (objects missing for more than a moment, flicker), copy this one over
  `glidepath.ini`. Shaders are then recorded in the first session and preloaded from the
  second, with no pop-in.

## How it works

- **Building ahead from a recipe file** (new in 0.5.2, as in the Lies of P and Khazan
  versions): `glidepath_recipes.bin` lists the pipelines the game is known to ask for -
  their settings and the hashes of their shaders, none of the game's shader code. While the
  game loads, the fix finds those shaders in the game's own memory (including the copies
  Unreal keeps compressed until first use) and builds each pipeline in the background
  before the game asks for it. Compute pipelines no recipe lists are built from the compute
  shaders found in memory.
- **Shader recording and preloading**: every shader pipeline the game builds is recorded in
  `glidepath_pipelines.bin` (beside the DLL, around 250 MB). At the next launch the
  recorded ones are built in the background, and when the game asks for one that already
  exists it gets it back at once. The file holds your PC's own compiled shaders, made by
  playing and never shared. Holding the pipelines costs about 1-1.5 GB of RAM.
- **Stand-in pipelines** (Option B), see above.
- **GPU memory suballocation** (from Ishimura Patch): the game's GPU memory requests -
  render targets and depth buffers included - are carved out of a few large blocks made
  ahead of time, instead of each one being a slow round trip to Windows and the driver.
  Both GPU pools together may take up to 30% of the graphics memory Windows gives the game
  (about 3.3 GB on a 12 GB card), none is added once the card is at 80% of its budget, and
  blocks that stay empty for 10 seconds go back to Windows (0.5.2).
- **Engine settings at every launch**: the fix writes a few settings into the game's
  `Engine.ini` (in `%LOCALAPPDATA%\SB\Saved\Config\WindowsNoEditor`) before the engine
  reads it: NVIDIA Aftermath crash tracking off, smoother level and texture streaming.
- The game's copy queue runs at high priority, so new areas' uploads finish sooner.
- Logs every hitch to `glidepath.log`, with what caused it, and saves a report if the GPU
  crashes.

Nothing in the game's files or code is modified. The fix hooks only Direct3D 12.

## Known limits

- **Large single memory requests.** At times the game asks for about 1 GB of GPU memory in
  one go; that is too large for the pool, and Windows makes the game wait about 260 ms
  for it.
- **Area loads.** The biggest frames (up to about 1 s) come when the game makes 1,000+ GPU
  resources at once while an area loads, much of it its own work.
- **Game updates.** `glidepath_recipes.bin` was made with the game's
  `SB-Win64-Shipping.exe` of 365,620,224 bytes. With another version of the game the file is
  not used (the log says so) until a new one is released; everything else keeps working.
- **Entering the game:** for about 10 seconds after the first load, frames of 40-375 ms
  while the area streams in (1,000+ GPU resources at once) - the game's own work.
- **`[Advanced] CacheCores`** (off): keeps the game on a Ryzen X3D's V-Cache die. With it
  on, the game's first loading took much longer (half the cores for its shader building);
  one test session with it on also crashed with a GPU error whose cause wasn't found.

## Settings

Everything is in `glidepath.ini`. **F9** switches the memory fix on and off while playing
(rising chime = on), **F8** marks a stutter in the log.
`[Shaders] Ahead = 0` turns building ahead off; `[Shaders] Async = 0` turns the stand-ins off; `[Shaders] Preload = 0` turns the shader
preloading off (recording carries on); `[Fix] SuballocateRenderTargets = 0` leaves render
targets to the game.

## Building

`build.bat` (Visual Studio or Build Tools 2022, "Desktop development with C++").
Output: `dist\winmm.dll` (and the same file as `dist\version.dll`).

## Changes from Ishimura Patch

Marked `GLIDEPATH` in the source.

- Loads as `winmm.dll` or `version.dll` (`proxy.cpp`; export list generated by
  `tools/gen_proxy.py` from Windows' own DLLs) and passes their functions through.
- `ue5.cpp`: writes the game's `Engine.ini` at launch from `[UE.SystemSettings]`, as
  one block that is replaced whole each time.
- `pso.cpp`: records the game's pipelines, preloads them at the next launch and hands
  back pipelines that already exist; stand-in pipelines (`[Shaders] Async`).
- Extra memory pools for zero-filled requests and an automatic pool cap (from the
  RESIDENT EVIL 4 version of this fix).
- `sampler.cpp`, `uecon.cpp`, `input.cpp`: a hitch recorder, an experimental
  console-variable setter and a controller recorder for test runs, all off in this
  profile.
- Dead Space / Frostbite-only parts left out: engine settings in memory
  (`frostbite.h`), the texture pool cap, the data read throttle, the development
  probe. Reflex is left to the game.
- This game's profiles: `profiles/StellarBlade-OptionB.ini` (B) and
  `profiles/StellarBlade.ini` (A).
- 0.4.x: stand-in pipelines; frame timing from the kernel's present calls when something
  else takes over DXGI's Present; private data on stand-ins passed to the real pipeline;
  binding to the game's own device on the primary GPU.
- 0.5.0 (from the versions for The First Berserker: Khazan and Lies of P): building pipelines
  ahead from a recipe file (`[Shaders] Ahead`, `tools/make_recipes.py`), compute
  pipelines guessed for unrecorded compute shaders (`AheadCompute`), render targets and
  depth buffers placed in the pool (`[Fix] SuballocateRenderTargets`).
- 0.5.1 (this game): `Engine.ini` goes to `WindowsNoEditor` when an Unreal Engine 4 game has
  never been started yet; compute guessing reads DXIL (shader model 6) shaders too;
  `[Advanced] CacheCores` (off by default); the fix's thread counts follow the processors
  the game may use; the memory scan for building ahead slows down when nothing new turns up.
- 0.5.2: building ahead from a recipe file on, with the file in the download; loads as
  `version.dll`, `winmm.dll`, `dinput8.dll` or `dxgi.dll` (only the first copy loaded runs),
  so it works next to CPS; less VRAM held (from the RESIDENT EVIL 4 version 0.4.4: one cap of
  30% of the budget for both GPU pools, no growing above 80%, blocks empty for 10 s go back,
  the zero-filled pool stops growing while mostly dead space) and 512 MB made at startup
  instead of 2 GB - a player on a 12 GB card reported the GPU at 100% and single-digit fps
  after changing outfits in the pause menu.

## Credits

- Ishimura Patch by lukeman3000 - the D3D12 suballocation, logging and crash report
  this is built on: https://github.com/lukeman3000/ishimura-patch
- MinHook by Tsuda Kageyu (`third_party/minhook`, its own license).

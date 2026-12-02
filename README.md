# Stellar Blade - Shader & Traversal Stutter Fix

**Based on [Ishimura Patch](https://github.com/lukeman3000/ishimura-patch) by lukeman3000.**
This is a separate fork (its engine is called Glidepath), not Ishimura Patch and not an
official version of it. See [LICENSE](LICENSE) - Ishimura Patch's license, included
unchanged as it requires.

Unofficial fan-made fix. Not affiliated with or endorsed by SHIFT UP, Sony Interactive
Entertainment or Epic Games.

Reduces the stutter in Stellar Blade (PC, DirectX 12, Unreal Engine 4): the shader compile
hitches while playing, and part of the hitching when the game creates hundreds of new GPU
resources in one frame as it streams in an area.

## Results (RTX 4090, Ryzen 9 9950X3D, one PC)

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

## Install

1. Download the latest release.
2. Copy `winmm.dll` and `glidepath.ini` into `StellarBlade\SB\Binaries\Win64\`
   (the folder with `SB-Win64-Shipping.exe`).
3. Play. The first session records the game's shaders (stand-ins cover the ones not built
   yet); from the second session they are preloaded. `glidepath.log` in the same folder
   shows what was applied.

The first launch's loading takes longer than later ones: the game builds thousands of
shader pipelines there.

**Uninstall:** delete `winmm.dll`, `glidepath.ini` and `glidepath_pipelines.bin` from that
folder. If `%LOCALAPPDATA%\SB\Saved\Config\WindowsNoEditor\Engine.ini` has a block ending in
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

- **Shader recording and preloading**: every shader pipeline the game builds is recorded in
  `glidepath_pipelines.bin` (beside the DLL, around 250 MB). At the next launch the
  recorded ones are built in the background, and when the game asks for one that already
  exists it gets it back at once. The file holds your PC's own compiled shaders, made by
  playing and never shared. Holding the pipelines costs about 1-1.5 GB of RAM.
- **Stand-in pipelines** (Option B), see above.
- **GPU memory suballocation** (from Ishimura Patch): the game's GPU memory requests -
  render targets and depth buffers included - are carved out of a few large blocks made
  ahead of time, instead of each one being a slow round trip to Windows and the driver.
  The blocks may take up to 40% of the graphics memory Windows gives the game, and none is
  added once the card is at 90% of its budget.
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
- **Building shaders ahead** (`[Shaders] Ahead`, as in the Lies of P and Khazan versions)
  is in the code but off: no recipe file ships for Stellar Blade. In a test it found
  almost every shader in the game's memory, but the cold first session above felt
  smoother.
- **`[Advanced] CacheCores`** (off): keeps the game on a Ryzen X3D's V-Cache die. With it
  on, the game's first loading took much longer (half the cores for its shader building);
  one test session with it on also crashed with a GPU error whose cause wasn't found.

## Settings

Everything is in `glidepath.ini`. **F9** switches the memory fix on and off while playing
(rising chime = on), **F8** marks a stutter in the log.
`[Shaders] Async = 0` turns the stand-ins off; `[Shaders] Preload = 0` turns the shader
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

## Credits

- Ishimura Patch by lukeman3000 - the D3D12 suballocation, logging and crash report
  this is built on: https://github.com/lukeman3000/ishimura-patch
- MinHook by Tsuda Kageyu (`third_party/minhook`, its own license).

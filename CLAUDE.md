# ferrofluid

Ferrofluid spikes on the beat, for Resolume Arena/Avenue, as two FFGL plugins
from one core: a pool of magnetic fluid over a coil, solved as a free surface,
rendered as a black mirror. C++/GLSL, CMake MODULE → universal `.bundle`
(macOS) + Windows `.dll`. MIT.

| | id | display name | bundle | type |
| --- | --- | --- | --- | --- |
| the pool, lit by soft boxes | `FE01` | `SW Ferrofluid` | `Ferrofluid.bundle`, `com.stoatworks.ffgl.ferrofluid` | source |
| the pool, reflecting the clip | `FE02` | `SW Ferro Over` | `Ferrofluid Over.bundle`, `com.stoatworks.ffgl.ferrofluid.over` | effect |

Read `AGENTS.md` before touching the nonlinear stress (the W form), the local
field approximation, the substep planner, the pool's size, the FFT, or the solved
spikes (`tools/spikes/`, `source/SpikeTable.cpp`, the spikes/deposit/combine passes).

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build -j8`
- Install to Resolume: `cmake --install build` (both bundles into Arena's Extra Effects)
- Render offline: `./build/fetest --out /tmp/frame.png` (the source on its defaults at 120 BPM, 3 s in)
- The Over: `./build/fetest --over --out /tmp/over.png` (the look card as the clip),
  or `--clip clip.rgba` (raw RGBA at `--size`, top row first)
- List parameters: `./build/fetest --list` (`--over` for the effect's)
- Set anything by name: `./build/fetest --set "Magnet=Uniform" --set "Bias=0.7"`
  (a standard control takes the host's 0..1; an option takes its name)
- Press something later: `./build/fetest --at 100 "Fire=1"`; music in the Audio buffer: `--kicks`
- As Resolume drives it: `--repeat N` (every frame drawn N times at one host time, as its
  preview, output and thumbnails do), `--millis` (SetTime in milliseconds, the unit left to
  the plugin's vote). Both work with `--out`, `--film` and `--pipe`
- Film: `./build/fetest --film 600 --size 1280x720 --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through it: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/fetest --over --pipe --size WxH | ffmpeg …`
- The summary line of `--out` gives the substeps, the current (in Ic and amps), m, max |h| and the steepest slope.

## The solved spikes (`tools/spikes/`, numpy and scipy, double)
- `source/SpikeTable.cpp` is GENERATED: never edit it. `python3 tools/spikes/generate.py`
  solves every fluid's branch (`--stage solve`: the axisymmetric seed then the hexagonal
  cell, hours on this Mac; `--stage hex` reuses the seed in `records/`) and writes the
  table (`--stage table`: minutes, needs `build/fetest` for the calibration).
- `python3 tools/spikes/check.py`: the table against its sources and records (byte for
  byte), the records still solutions, the solver against Gollwitzer et al., the circle
  against the hexagon. `verify.sh` runs it.
- `python3 tools/spikes/convergence.py`: the table's records re-solved at other
  resolutions (an hour or more); writes `records/convergence.json`.
- One thread a worker: the scripts set `VECLIB_MAXIMUM_THREADS=1` (numpy and scipy
  are on Accelerate here) and `OPENBLAS_NUM_THREADS=1`.
- Never edit `generate.py`, `solver.py` or `branch.py` while a solve is running: the
  workers are spawned processes and import the files as they are when they start.

## Verify
- Everything: `tools/verify.sh` (shader hygiene, `glslc`, the submodule pin, a fresh
  universal build with no warnings, both bundles through lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest`; every GPU check at 1280x720 and 320x180; four of them
  again on Apple's software renderer; `--offline`; `--pipe` for both; the spike table's
  checks; Repeats (each plugin filmed 90 frames once and with `--repeat 3`, on the defaults and
  on Onset with `--kicks`, bytes compared); the negative controls; 17 mutants; the sweep; the
  Arena presets; the bench): 11 to 19 minutes on
  this Mac, more when other builds share it. In a sandboxed Claude session set `TMPDIR`
  to a writable scratch directory, or `glslc.sh` hangs on its heredoc.
- **No GL** (`--offline` runs these and their negatives): `--coil` (the L/R lag,
  the AGM, a loop and the solenoid against Biot–Savart), `--beat` (a pulse
  starts on its beat, inside its frame), `--names`, `--cues`.
- **The solver**: `--fft` (the Stockham transform against an O(N²) DFT),
  `--dispersion` (each mode against the closed-form damped oscillator),
  `--onset` (Mahr & Rehberg's H_c; the sweep's threshold against M_c),
  `--wavelength` (k_c from the heights and from the picture), `--hexagons`,
  `--hysteresis` (the solver against the model's own three-mode reduction),
  `--spread` (the pattern's edge over a coil), `--fit` (Three Coils at the top of
  Coil Spread still fits the periodic pool, every fluid), `--extremes` (the corners
  stay finite and bounded).
- **The light**: `--mirror` (the Over at R = 1 returns the clip to the pixel,
  mirrored), `--fresnel` (each pixel's reflectance over R0).
- **The solved spikes**: `--spikes` (a lattice of the pool's spikes at equilibrium is
  the table's cell, from the camera's height field and from the picture), `--blend`
  (a spike part-grown is that share of the table's), `--coilspikes` (over a coil,
  tallest on the axis; also reports rolls or hexagons), `--calibration` (no GL: the
  pattern engine's fold and onset height are the solver's).
- **The rest**: `--audio` (also: every frame followed by two at dt 0 reads the same),
  `--resize`, `--state` (a host's own vertex array, buffer, program, eight texture units,
  read framebuffer, active unit, blend, scissor, clear colour and alignments come back from
  InitGL, six frames with a repeat, and DeInitGL; six checks). `--mirror` also has a
  premultiplied keyed clip (+2).
- **The host's habits** (v0.1.1): `--repeats` (six cases, both plugins: every frame drawn
  three times = drawn once, float for float, with 0.1 ms jitter and on the music too),
  `--clock` (four: ms from 499 million and seconds, drawn once and three times; settled by
  frame 8, no step at the hand-over; paced to the wall, ~2 s), `--diag` (two: the first
  constructor under 1 ms with nothing on disk; InitGL makes the log folder through a quoted
  path; run it in its own process).
- The checks can fail: `./build/fetest --negative` (22 wrong models; the 22nd takes the
  repeat guard out), `tools/mutate.sh` (17 mutants).
- No dead controls: `python3 tools/sweep.py` (both plugins; `--bare` drops the
  contexts and lists the controls that need one).
- Render cost: `./build/fetest --bench` (also "an instant twice": a repeat's own cost at
  1080p, both plugins; "Coil Size moving": wall time a frame with the slider still and
  moving); one transform alone: `--fftbench`.
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout).
- `FETEST_RENDERER=software` runs any of it on Apple's software renderer (slow:
  verify runs only fft, mirror, fresnel and state there).
- `FETEST_TRACE=1` with `--hysteresis` prints each sweep's amplitudes.
- The derived-stress prototype (not shipped): `tools/research/ferrohydro/`, numpy only;
  `python3 -I checks.py` there reproduces AGENTS.md's numbers.

## Notes
- **The state is spectral.** `state` holds (h_k, v_k) per mode. A substep is the
  exact damped oscillator per mode at G_ref (cos/sin or cosh/sinh: the only trig
  in the GLSL, and `verify.sh` enforces that), then a kick by the real-space
  stress, transformed. Transforms are RGBA: two complex fields at once.
- **The pool is fixed per fluid**: 512×256 cells, 12 to a critical wavelength,
  whatever the host's raster. The camera reads a 1024×512 surface made by
  zero-padding the spectrum, so its heights and slopes are spectrally
  interpolated, not bilinear.
- **Bias and Gain are in units of the critical current** I_c: the current at
  which the pool's strongest point reaches onset. `fetest --out` prints it in amps.
- **Substeps come from a plan** (`planSubsteps`): the largest step whose
  symplectic-Euler map is stable at every wavenumber for the frame's strongest
  stress, capped at 2 ms and 48 substeps. Time beyond 48 is dropped and logged,
  never run unstable.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the
  element index; Fire and Settle act on the rising edge.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. In
  ProcessOpenGL a draw whose host time moved less than `kRepeatSeconds` (0.0005 s, raw
  time × the voted scale) is a repeat, for up to `kMaxRepeats` (8) in a row; more is a
  stopped clock. A repeat skips the clock and its vote, audio, beat, presses, drive and
  substeps, re-shows the camera's surface unless its `SurfaceKey` changed, and always
  renders. Anything new that integrates over time goes inside the `!repeated` branch.
- **A follower that snaps when dt is 0 is corrupted by repeats** (and by the clock's
  hand-over frame and a stopped clock): in `Audio.cpp` dt 0 moves nothing; only the first,
  unprimed frame snaps.
- **`ScopedGLState` (`GLState.h`) wraps InitGL, ProcessOpenGL and DeInitGL**: ffglex's
  Scoped* bindings reset to 0 on exit, and an allocation binds on whichever unit is
  active. It puts back, as found, the viewport, framebuffers, program, VAO, array buffer,
  units 0–3 (`kUnitsUsed`), active unit, colour mask, blend/scissor/depth/cull, clear colour
  and pack/unpack alignment. A pass that binds a fifth unit must raise `kUnitsUsed`.
- **The Over's input is premultiplied**: the screen's colour is linearised as it arrives,
  never scaled by its alpha again.
- **`updateTables`**: the fluid's table (about 2 ms of CPU) and its log line follow the
  Fluid (and Magnet, for the log), never Coil Size or Coil Spread.
- GLSL reserved words (`patch sample input output filter common active half
  layout flat packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh`
  greps for them.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no
  host can instantiate the plugin.
- `ferrofluid_core` is an OBJECT library: each plugin registers itself from a
  file-scope constructor nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- `source/StoatworksAbout*.h` and `ATTRIBUTIONS.md` are generated by
  stoatworks-backend's `sync-about.py` and `sync-attributions.py`; edit them there.
- Public at https://github.com/stoatworks-labs/ferrofluid, released v0.1.0
  (2026-10-28); v0.1.1 next (the Arena presets and the host fixes).

## Browser demo
- `demo/` is the page at https://ferrofluid-demo.stoatworks-labs.com (Cloudflare Worker
  `ferrofluid-demo`, a ROUTE on a proxied AAAA 100:: record -- the zone's custom domains
  are full; deleting the record takes the page dark with a green deploy). `deploy.yml`
  redeploys it on a push to main; by hand: `cf-run npx wrangler deploy`.
- `demo/shaders.js` and `demo/spiketable.js` are GENERATED: after changing
  `source/Shaders.cpp` or regenerating `source/SpikeTable.cpp` run
  `python3 demo/tools/check_shaders.py --write`; verify.sh fails on drift, on a new piece
  the check does not list, on a change to how pieces are joined, and on a change to the
  `Table` row's shape.
- `demo/plugin.js` ports the CPU half (PORT block: Controls, Fluid, Coil, Drive, TableFor;
  FRAME block: Ferrofluid.cpp's ProcessOpenGL). Nothing checks it but a reader: change the
  C++ and the port with it, and compare a frame against `fetest` again (AGENTS.md, the
  browser demo, has the recipe and the last numbers).
- The page's clock governor (`hostTimeFor`) is the one thing it does that the plugin
  doesn't; the disclosure on the page and AGENTS.md say so.
- v0.1.1's repeat guard and fluid-table caching are NOT in the port (a browser never draws
  an instant twice), and no demo check covers that. The Over's premultiply fix is GLSL, so
  the page has it.
- After any edit to the page's text, run `python3 demo/tools/check_shaders.py`.
- `demo/vendor/` is the shared kit: never edit it, re-vendor from
  `stoatworks-backend/resolume-demo/`.

## Arena presets
- Six each, all Arena-only (there is no Preset control). SW Ferrofluid
  (`presets/arena/Sources/SW Ferrofluid/`): Studio Beat (the defaults), Bass Breather, Onset
  Stabs, Three-Band Trio, Hex Field, Slow Honey. SW Ferro Over
  (`presets/arena/Video Effects/SW Ferro Over/`): Shatter on the Beat (the defaults), Bass
  Ripple, Spotlight Coil, Trio Warp, Glass Hexes, Angled Stage. Ledger `FE01`
  (`arena_presets_embed(ferrofluid_core … FE01)`); both bundles carry all twelve.
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Audio and Threshold (both), Mix and Opacity (the Over). Fire and Settle are events,
  never stored; the About block is never carried. A control a preset doesn't name is written
  at its default.
- Bass Breather, Three-Band Trio, Bass Ripple, Trio Warp (Fire On Off, the bands) and Onset
  Stabs (Onset) are flat with no audio; Glass Hexes is still by design (Gain 0).
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Not done yet
- In Arena on macOS (REST: v0.1.0 in 7.28.1, every control without sound live; v0.1.1 in
  7.29, the twelve presets listed, recalled exactly and drawn as stills, never watched
  moving) and Windows (win-lab, v0.1.0's zip: both load and register, the source passes; the
  Over's picture couldn't be measured, the capture went black for the bare clip too).
  v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins from the CI build with every control as declared, and the gate passed 15 checks and failed none (2 skipped: win-lab has no sound device); the preset check didn't finish there, because Arena on that software renderer stops answering its REST API under Ferrofluid's load (no crash was recorded), so the presets are proven on macOS only. No host has played it any music. v0.1.1's fixes are
  proven by the harness, not in Resolume.
- No OpenFX port, no Preset control (the twelve presets are Arena-only).

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).
InitGL opens it, never the constructor; the folder is made by mkdir(2), never a shell. The
one exception: inside Arena/Avenue the first constructor installs the presets, and its
logger (`presetLog`) opens the log itself. So the constructor touches the disk only inside
Resolume.

    ~/Library/Logs/ferrofluid/ferrofluid.YYYY-MM-DD.log
    %LOCALAPPDATA%\ferrofluid\logs\ferrofluid.YYYY-MM-DD.log

`FERROFLUID_LOG_DIR` overrides the folder.

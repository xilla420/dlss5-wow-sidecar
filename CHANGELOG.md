**English** | [Русский](CHANGELOG.ru.md)

# Changelog

What changed, and when. Entries for 0.1.0 through 0.1.2 are condensed from the
published release notes rather than written after the fact; the wording is
theirs, shortened.

## How this file works

**Versions are `MAJOR.MINOR.PATCH`, and the project is pre-1.0.** Before 1.0
there is no major number to bump, so the rule is the one semver states for
`0.x`: a release that changes behaviour people depend on raises the **minor**,
and a release that only fixes things raises the **patch**. Reaching 1.0 is a
decision about the project, not an outcome of the numbering.

**A tag is the release.** `vX.Y.Z` on `main`, matching the `VERSION` in
`CMakeLists.txt` — which is the single source of that number. It reaches the
binaries through `cmake/Version.h.in`, so the window title, the log's first
line and the tag cannot disagree.

**Entries go under `Unreleased` as the change is made**, in the pull request
that makes it, not gathered up at release time. A change nobody wrote down is a
change whose reason is gone by the time anyone needs it.

**Each entry says what it means for somebody using the program.** "Fixed a
device-id range" is a commit message. "The RTX 5070 was refused as unsupported"
is what the reader is looking for.

---

## Unreleased

- **A Vivid look on the Tuning page.** It uses the DLSS 5 add-on's Cinematic style
  and raises surface detail, for the punchier, shinier picture other DLSS 5 tools
  show by default. Pair it with 2× strength to go further. Faces and text show the
  model's mistakes more readily, so Recommended stays the default.

## 0.7.0

WoW: Forever is supported. The overlay runs over it the same way it runs over
Retail. Nothing changes for Retail, Classic or 3.3.5a.

### Added

- **WoW: Forever support.** Keep **Retail & Classic** selected and run the game in
  borderless windowed mode. **Detect** now looks for a `_forever_` folder beside
  the other game folders, and the sidecar refuses to install inside one. An install
  Windows has no record of, such as one in its own separate folder, has to be
  chosen with **Browse...** on the Setup page.

## 0.6.1

Nothing changes in how the overlay runs. This release makes the download
checkable: it says where every file in the zip comes from, and shows how to
rebuild the two executables and confirm they match. If 0.6.0 works for you,
there is no need to update.

### Added

- **A guide to verifying a release.** [docs/VERIFYING.md](docs/VERIFYING.md)
  covers checking the download, rebuilding both executables from the tag and
  comparing them byte for byte, and the origin, signature and hash of each
  third-party binary. A clean rebuild of `v0.6.0` matches the shipped
  executables apart from the 6 bytes of the link timestamp.
- **Releases record what built them.** `BUILD-MANIFEST.json` now names the CMake,
  MSVC, Windows SDK, `dxc` and NVIDIA SDK versions, and `SHA256SUMS` lists every
  file in the zip, not just the zip. Packaging refuses a working tree with
  uncommitted changes.
- Configuring prints the shader compiler's version, and warns on an SDK build
  when it is not the `dxc` releases use. The shaders are embedded in
  `wowsidecar.exe`, so a different `dxc` cannot reproduce a release.

### Fixed

- **THIRD-PARTY-NOTICES.md credited the DLSS 5 add-on to RenoDX without saying
  where the file came from.** It is a RenoDX development build repackaged on
  Nexus Mods, not an official RenoDX release, and no upstream checksum exists
  for it. The notice now says so and links the source.

## 0.6.0

The ghosting behind characters and on camera turns is fixed, and RTX 50 cards now
run NVIDIA's newer DLSS 5 310.9.16, which costs about 40% less GPU time per frame.
RTX 40 cards keep the 310.8 build that runs on them.

### Added

- **A choice of neural runtime.** The release now carries two builds of
  `nvngx_dlssnr.dll`, under `runtimes\latest` and `runtimes\compatible`, and
  **Tuning → Neural runtime** picks between them. *Latest* is NVIDIA's signed
  310.9.16: on an RTX 50 card it cut the neural pass's GPU time from 2.85 to
  1.7 ms per frame at 1280x720, and the overlay's own video memory by about
  60 MB. It runs only on RTX 50. *Compatible* is the Ada-patched 310.8.0 the
  previous releases shipped, which runs on RTX 40 and RTX 50. *Automatic*, the
  default, takes Latest on RTX 50 and Compatible on RTX 40. The overlay copies
  the chosen build next to itself at each launch; `neural_runtime` in
  `sidecar.toml` holds the choice. Installs without a `runtimes` folder keep
  using their loose `nvngx_dlssnr.dll` as before.

### Fixed

- **Moving things left translucent trails, and turning the camera smeared the
  picture.** The motion vectors handed to the neural pass pointed the wrong
  way, so every frame blended in history from twice the real motion away. This
  had been there since the first release and was misread as the cost of
  estimated motion. They now point the right way, which a camera-pan test
  confirms on hardware: DLAA's error against the true frame drops to a third of
  what 0.5.0 produced.
- **More neural passes made the ghosting worse.** Every extra pass was told the
  scene had moved by a whole frame, so passes compounded the smear. Passes after
  the first now see the scene as still, which it is.
- History is dropped after a gap in the capture (alt-tab, loading screens, the
  game minimised), instead of being blended into the first frames back.

### Added

- **Disocclusion handling.** Each motion vector is now checked against the
  previous frame. Where a turning camera uncovers new ground, or a character
  uncovers what was behind them, or a spell effect moves in a way optical flow
  can't follow, the pixel is shown from the present frame instead of the
  neural pass's stale history. DLSS is told the same thing through its
  bias-current-colour mask. `disocclusion_fallback` in `sidecar.toml` sets how
  far to fall back (0 to 1, default 1).
- `invert_motion = true` in `sidecar.toml` flips the motion vectors back. It is
  a diagnostic for comparing the old and new behaviour, not a setting to play
  with.

## 0.5.0

World of Warcraft 3.3.5a (Wrath of the Lich King, build 12340) is now supported,
and the manager is redesigned to be more compact.

### Added

- **A game client switch: Retail & Classic, or 3.3.5a Wrath.** It sits in the
  header and decides which folder is scanned, which window check applies, and
  what Setup tells you to do. Each client keeps its own folder, so switching back
  and forth loses neither.
- **3.3.5a setup and checks.** Setup shows the two ways to get a capturable window
  (Windowed Mode and Maximized in Video options, or `gxWindow` and `gxMaximize` in
  `Config.wtf`). Checks add a WoW folder row that looks for `Wow.exe` and, for
  3.3.5a, `Data/common.MPQ`. A `d3d9.dll` beside a 3.3.5a client is reported as a
  warning, because it is usually DXVK; the other injector names still block. If the
  game and the selected client disagree, the window row says so.
- **A "Ready to play" checklist** on Status that ticks itself off: files, checks,
  game window, start.

### Changed

- **A more compact manager.** One header row, icons in the side rail, the theme and
  language at the foot of the rail, a one-line save bar, and status pills on the
  checks board. The welcome panel shows a frozen fortress while 3.3.5a is selected.
- The first-run notice has its own language picker, so it can be read before it
  is accepted.

### Fixed

- **WoW 3.3.5a (Wrath, build 12340) was never detected.** Its window class
  carries the graphics API in its name (`GxWindowClassD3d`, `GxWindowClassD3d9Ex`,
  `GxWindowClassOpenGl`), and the sidecar only knew the bare `GxWindowClass`, so
  it reported WoW as not running. 3.3.5a has no "borderless" option: use
  **Windowed Mode** with **Maximized** ticked in Video options, which gives the
  same borderless window.
- In Arabic, text set beside the welcome picture wrapped one letter per line.
- **3.3.5a players were told to cap the frame rate in a way that halves it.** The
  game's own `maxFPS` limiter is coarse on Windows 11: with the overlay running and
  the game in the foreground, `maxFPS 60` delivered about 35 fps, while uncapped,
  vsync and `maxFPS 120` all held 60. Setup and the Status advisory now point
  3.3.5a players to the driver's **Max Frame Rate** for `Wow.exe` instead.

## 0.4.0

The manager now separates everyday use from detailed tuning, with an illustrated
welcome page and settings controls that stay within reach.

### Added

- **Easy / Advanced modes.** Easy is the default; Advanced reveals individual
  rendering settings, editable hotkeys, timing diagnostics and logs. Existing
  setup, checks, presets, strength choices, themes and languages remain available.
  Switching modes preserves every rendering value.
- **Original generated citadel artwork**, embedded in the executable, with
  theme-aware shading. The header separates preferences from the main action.
- **Persistent Save / Discard controls** on every page, visible save errors, and
  an unsaved-change dialog on close. Interface preferences save independently
  from unfinished rendering edits.
- Keyboard navigation for primary actions, presets and strength buttons.
- Regression tests for mode persistence, rendering resets and preset detection.

### Fixed

- Resetting rendering now preserves language, theme, mode, scale, WoW path,
  hotkeys and mask calibration.
- Custom hook, HDR and optional strength values no longer appear as Recommended.
- Start is cancelled when pending settings cannot be saved; add-on settings
  write failures are reported rather than silently ignored.
- Fixed the first-run dialog position on scaled displays.

Includes the previously unreleased 0.3.0 changes below: three themes, ten
languages, 1x/2x/3x neural strength, configurable hotkeys and the project website.

## 0.3.0

A new face for the manager, in ten languages, and a way to make the neural pass
stronger.

### Added

**Neural strength: 1×, 2× or 3×.** The runtime could already run the neural
filter more than once over a frame, but only by editing `sidecar.toml`. The
Tuning page now offers it as three cards. Two and three passes move the picture
further from the original, towards the look of the demonstration videos, and
each costs roughly another full pass of GPU time. The Status page shows the pass
count that is actually live (`reshade-hosted DLSS 5 NR x2`), not the one the file
asks for.

**Three looks, chosen at the top of the window.** *Stormwind* is the game's Esc
menu: carved stone, a double gold frame, red buttons with a gold rim.
*Quest log* is a parchment page in dark ink with a wax-seal start button.
*Dragonflight* is the modern UI: dark slate, hairlines, gold corner brackets.
Each has its own typefaces (Cinzel, IM Fell English, Marcellus, over Alegreya
Sans, Alegreya and Inter), embedded under the SIL Open Font License, and its own
generated background art. No artwork from the game is used. The setting is
`theme` in `sidecar.toml`.

**Eight more languages:** Spanish, German, French, Turkish, Arabic, Simplified
Chinese, Japanese and Korean, alongside English and Russian. The picker lists
each language in its own script. The font atlas carries only the characters the
chosen language uses, so Chinese costs a few hundred glyphs rather than tens of
thousands. Arabic is shaped and laid out right to left by the manager itself,
since ImGui does neither. A few sentences are assembled from pieces at runtime,
and in Arabic those stay English rather than come out in the wrong order.

**Hotkeys for everything you do mid-game.** Ctrl+Alt+D shows or hides the
overlay — the A/B comparison, without alt-tabbing to the manager. Ctrl+Alt+H
does the same for the frame-time HUD, and Ctrl+Alt+S starts or stops the overlay
while the manager sits minimised. All three can be rebound or switched off on
the Tuning page or under `[hotkeys]` in `sidecar.toml`; Ctrl+Alt+Backspace stays
the panic switch. They are `RegisterHotKey`, like the panic switch — no keyboard
hook, and the import scan still passes.

**A project website** at https://xilla420.github.io/dlss5-wow-sidecar/, with a
before/after slider over real captures, so people searching for DLSS 5 in WoW
find this rather than a forum thread telling them to put ReShade next to
`Wow.exe`.

### Changed

**The README is short now.** It covers what this is, how to start, the hotkeys,
the settings and whether it is safe. The measurements, the pipeline, the safety
invariants and the build instructions moved, unchanged, to
[docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md).

## 0.2.0

Three things that were broken or missing rather than merely unpolished, and the
first release with an interface in a second language.

### Fixed

**The RTX 5070 was refused as an unsupported card.** The device-id table mapped
Blackwell over two ranges and GB205 continues neither: the 5070 is `0x2F04`,
past an unused gap, so a shipping RTX 50 card fell through to Unsupported. The
runtime exited with "RTX 40 or RTX 50 required" and the manager's Checks page
showed a failure — on exactly the class of card this exists for. The ids now
come from the display driver's own INF, and the tests name the whole published
desktop line rather than the two parts that happened to be to hand.

**The injector scan was never actually running.** It is the safety claim this
project is built around, and the folder it scans lived in a local variable in
the manager's frame loop rather than in the config, so every launch started
empty and the check reported "No WoW folder set, so nothing was scanned" —
permanently. The second half of the same guard, which refuses to run with the
sidecar installed inside the game's folder, could not fire either.

**Paths outside ASCII were corrupted in both directions.** `std::filesystem::path`'s
narrow accessors go through the process code page rather than UTF-8, and every
path here crosses the boundary between Windows and the interface at least
twice. A folder such as `D:\Игры\World of Warcraft` was drawn as mojibake and
read back as a directory that does not exist. ASCII-only paths hid it
completely.

### Added

**The WoW folder is a real setting, with a folder picker and detection.** It is
found from Battle.net's own uninstall entry, preferring the folder that holds
`Wow.exe` over its parent — an injector has to sit beside the executable to be
loaded by it, so scanning the parent proves nothing. Detection that finds
nothing leaves the field alone rather than inventing a path. The path is kept
in `sidecar.toml` and the text field no longer truncates at a fixed length.

**A Russian interface, with English still the default.** The switch is in the
header and reachable before the first-run notice is accepted: somebody who
cannot read the notice has to be able to change the language before agreeing to
it. The Windows locale is deliberately not consulted — every screenshot in the
documentation is English. Log lines stay English in both languages, because the
log is what travels back to the maintainer in a bug report.

**The interface scales itself.** The process declares per-monitor DPI
awareness and sizes its fonts and layout from the display. DPI alone is not
enough: a 49-inch panel at 100% scaling reports 96 DPI and is telling the truth,
while the interface on it is still unreadable across a desk. What DPI cannot
express is viewing distance, and physical size is the best proxy for it. The
controls that hold text now measure that text rather than trusting a constant,
so a longer translation cannot run out of its button. `ui_scale` in
`sidecar.toml` overrides the measurement; it is read once at startup,
because rebuilding the font atlas mid-frame is not something an
interface should do to itself.

**Multiple neural passes, off by default.** The public demonstrations for this
game run the filter three times; measured here, three passes change the frame
nine times more than turning the neural pass on at all -- and do it by removing
a quarter of the edge detail. `neural_passes` exists so that can be tried and
seen rather than argued about. One stays the default.

**The Log page shows the overlay's log** beside the manager's own. The manager's
half of any failure is the same two lines; the answer lives in the other
process's file, which previously meant opening a text editor in the install
folder.

**The version is on screen** — in the window title and at the foot of the
navigation rail — so a screenshot says which build it came from.

### Checked

**`ci/check_translations.py`**, alongside the existing import-invariant check.
Translations are keyed by their English source text, which makes a missing
entry harmless — the English shows — and a stale entry invisible: edit an
English string and its translation silently stops matching. The check catches
that, and has tests of its own.

**CI runs again.** Every run had failed since the `windows-latest` image became
the Visual Studio 2026 one: the workflow named "Visual Studio 17 2022", CMake
answered that it could not find any instance of Visual Studio, and the job died
at configure. The build, the tests and the invariant check had not run on any
commit for weeks.

---

## 0.1.3

Released before 0.2.0's work was merged, so the two overlap: the RTX 5070 fix
described under 0.2.0 above shipped here first.

### Fixed

**The RTX 5070 was refused as an unsupported card.** GB205 is `0x2F04`, past an
unused gap the Blackwell device-id table did not cover, so a shipping RTX 50
card fell through to Unsupported and the runtime would not start. Checking the
display driver's own INF rather than the bug report also turned up `0x2F06`, a
second RTX 5060 in the same block, which was refused for the same reason.

**The overlay was black on a display with scaling set above 100%.** Both
executables were DPI-unaware, so Windows reported a 2560×1440 game window as
2048×1152 at 125%. Windows Graphics Capture is not virtualised and delivered
frames at the real size, so the ring textures and the captured frame had
different dimensions — and `CopyResource` across a size mismatch returns void
and copies nothing. The ring slot stayed zeroed and presented as pure black,
with healthy counters, correct pacing and an empty log, which is why it looked
like a working pipeline and reproduced even in passthrough.

Both entry points now declare per-monitor-v2 awareness. `DeviceBridge` also
refuses a frame whose dimensions do not match and logs both sizes, because a
silent all-black overlay is the worst way for that class of mistake to present
itself.

## 0.1.2

### Fixed

**The Status page no longer moves under the cursor.** Advisories sat above the
buttons, so every time one appeared the page jumped and buttons slid away
mid-click. The buttons now sit above the diagnosis, the advisory lives in a
fixed-height box that says something in every state, and each condition
switches with hysteresis so a frame rate sitting on a threshold no longer
strobes the message on and off.

**GPU memory reports what actually matters.** The old bar showed usage against
a per-process budget that Windows keeps generous until contention bites — it
read *1256 of 15280 MB*, apparently plenty, while the card was full and the
driver was already paging. It now also reports memory pushed out into system
RAM, which is the real alarm: non-zero means every frame is waiting on the PCIe
bus. It caught 105 MB spilled on the first run with a reading that had looked
comfortable. The bar is also relabelled to say it is the sidecar's own share,
not the whole card.

## 0.1.1

### Fixed

**Only the DLSS 5 add-on runs.** ReShade's default pointed its effect search at
the sidecar's own directory, so any `.fx` dropped in beside it would have been
compiled and blended on top of the neural pass with nothing to say so. The
search paths are now pinned at a directory that does not exist.

**Clearing an advanced strength actually clears it.** "Unset" meant "skip the
key", and skipping a key in a merge leaves whatever was there before — so a
value from an earlier session survived every later save while the manager
reported the setting as untouched.

**The runtime exits when the game closes.** Restarting WoW used to leave a
zombie: the render loop stopped and the overlay hid itself, but the process
stayed up with its control channel open, so the manager went on reporting
"Overlay: running".

**The Status page explains a bad frame rate instead of leaving you to guess.**
Captured-versus-presented frames, a GPU memory bar, and a four-way split of
where each frame's time goes. When the overlay falls short of the capture rate
it says the game is competing for the GPU and points at the fix.

## 0.1.0

First release. Everything needed to run, in one download.

Superseded by 0.1.1, which fixed three problems in it: ReShade's effect search
pointing at the sidecar's own directory, clearing an advanced strength not
clearing it, and a restarted game leaving the runtime up with a dead render
loop.

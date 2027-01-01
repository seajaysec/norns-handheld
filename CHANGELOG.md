# Changelog

## 0.1.12 (pre-release)

USB instruments and audio interfaces, in and out. Tested on an RG35XX Pro with
a simulated USB instrument (44.1 kHz, audio both ways and MIDI), not yet with a
real one.

- USB audio works with devices that only run at 44.1 kHz. They were opened at
  48 kHz, which failed silently.
- USB audio starts by itself when a device is plugged in, with or without a
  script loaded.
- New Studio > USB page: what is plugged in, sound in and out with their own
  levels and meters (separate from the speaker volume), MIDI channels, and who
  sets the tempo. For a device with more than two inputs: pick a pair, or mix
  them all to stereo.
- USB MIDI devices plugged in while norns runs are found. Most were missed on
  systems without udev.
- USB MIDI devices also play MIDI port 1, where most scripts listen. The
  handheld's own pad keeps it too.
- Unplugging a MIDI device while a script uses it no longer crashes norns.
- A mod that fails to load no longer stops the others from loading.
- Mods that open files relative to / load.

## 0.1.11 (pre-release)

- norns waits up to 60 seconds for SuperCollider at start-up. The stock
  12 seconds ran out on a handheld with a large script library, which
  showed SUPERCOLLIDER FAIL although SuperCollider was starting normally.
- Installing scripts whose community entry links to a release zip, a branch
  page or a single file now works (for example ndls, rpls, eels, Eastwind,
  intervaltrainer).

## 0.1.10 (pre-release)

- Library: discovery shows the official norns community scripts. START on
  the category grid adds the wider list (public scripts outside the official
  set); the first time, a 15-second notice explains what that list is.
  Installed always shows everything on the device.
- README: how scripts are adapted at install time, and how to report or fix
  scripts that don't work.

## 0.1.9 (pre-release)

- Play: at most 8 notes sound at once. A new note releases the oldest, so
  stacked or latched chords can't pile up voices until the audio breaks up.

## 0.1.8 (pre-release)

- Messages in the grid, arc and Play view panels wrap onto a second line
  instead of being cut off. The Play view's opening message is shorter.

## 0.1.7 (pre-release)

- Themes carry through the Studio, the grid, arc and Play views, and the
  piano keys, using the theme's middle colours, not just its background and
  text.
- K1-K3 default to a lighter shade of E1-E3 (one colour family per column),
  and the E/K chips always show their colour.
- The control guides in the grid, arc and Play views use the Studio's text
  size and are readable. Long entries wrap instead of being cut off.

## 0.1.6 (pre-release)

- Knob colours are learned per script and kept. A part takes a control's
  colour once that control has clearly moved it, and keeps it through
  redraws, page changes and playheads. Each script's map is saved in
  `colour-maps/` next to `controls.conf`, so a script looks the same
  every time it opens.
- Studio: the right stick changes values (faster the further you push it),
  and the left stick moves up and down. The D-pad does both, as before.

## 0.1.5 (pre-release)

- D-pad steps in norns menus move one row again. A K1 key-up could be lost
  (for example when its button was released during a Menu chord), which left
  menus in fast-scroll mode, so SELECT moved 6 rows per step.
- Installing a script now also installs scripts it includes from another
  script's lib folder. Example: orgnwrms needs wrms.

## 0.1.4 (pre-release)

- Params: file params (a script's sample slots) can be set. A opens the
  sound browser at the param's folder: A picks a sound, X listens first, B
  goes up a folder or cancels.
- Library: Installed opens the category grid for just the installed
  scripts, with a count per category.
- The Studio's layout is roomier: type is sized for the screen's pixel
  density, all tabs fit, and the extra hint lines are gone.

## 0.1.3 (pre-release)

- Connecting a Bluetooth or virtual input device while norns runs no longer
  crashes matron. Before, a device with no USB product name gave matron a
  null name and made it exit.
- No more "dev_monitor error: no device data" log lines on systems without a
  udev daemon.

## 0.1.2 (pre-release)

- SYSTEM > UPDATE no longer downloads the Raspberry Pi release, which can't
  run here. It says that updates come with a new release of this package.
- SETTINGS > DISPLAY (OLED brightness, contrast and gamma) is removed; the
  Studio's Look tab sets the screen.
- USB MIDI, HID and serial devices plugged in after norns starts are detected
  on systems without a udev daemon. When one runs, norns uses it as before.

## 0.1.1 (pre-release)

Memory and CPU
- JACK runs with a 64-port limit. Its default reserved about 107 MB of shared
  memory (RAM) for ports norns never creates.
- softcut's 128 MB of buffers is only resident once something records into it
  or loads into it. Clearing the buffers now returns the memory.
- The USB audio router (warp_pipe) no longer starts subprocesses every 3 s
  while no USB audio device is connected.
- The session supervisor no longer polls.

Script compatibility
- 32-bit SuperCollider plugin packs (e.g. the one paracosms installs) are
  matched to the image's builds by UGen name, not exact file name. Plugins
  set aside earlier are linked back once a build exists.
- Added SuperPoll, SuperBinaryOpUGen and Pokey to the image.
- When a script adds SuperCollider code while norns runs (a first-run setup,
  for example), the restart prompt appears.

System
- The studio and warp_pipe mods are always on. The Studio, the ingenue Mods
  page and SYSTEM > MODS no longer disable them.
- `levels = lcd` (the default) names the brighter level curve. `oled` still
  works, and `linear` gives the old look.
- The restart prompt appears after installs that need a restart: restart now,
  remind in 10 minutes, or don't ask again.
- Go helper programs used by catalog scripts are built into the image.
- SuperCollider start-up failures are diagnosed and fixed automatically.

## 0.1.0 (pre-release)

First release for NextUI on the TrimUI Brick Pro (and Brick, untested on hardware).

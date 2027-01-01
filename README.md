# norns-handheld

[monome norns](https://monome.org/docs/norns/) for gaming handhelds: real norns
(matron, crone, SuperCollider, maiden) with a gamepad-first host on top.

- NextUI on the TrimUI Brick / Brick Pro (`Norns.pakz`)
- PanicOS on the Anbernic RG35XX family, as a PortMaster port (`norns-hh-portmaster.zip`)

**Status: 0.1.12 pre-release.** Tested on a TrimUI Brick Pro and an RG35XX Pro
(PanicOS). The original Brick is supported but untested on hardware.

## Install (PanicOS / PortMaster)

Unzip `norns-hh-portmaster.zip` into `roms/ports`, which gives you `Norns HH.sh` and
`norns-hh/`, then start **Norns HH** from Ports. PipeWire is paused while norns
runs and restarted when you quit. Your data lives in `norns-hh/user/`.

## Install (NextUI)

1. Download `Norns.pakz` from the release.
2. Unzip it at the root of the SD card. That gives you `Tools/tg5040/Norns.pak`.
3. In NextUI, open **Tools > Norns**.

The first launch prepares a 2 GB storage image on the card, which takes a minute.
Later launches take about 20–30 s.

## Using it

- **Menu + Select** quits to NextUI. Holding **Menu** shows the chord cheat sheet.
- **Menu + X** opens the Play view (keys / chords into the running script).
- **Menu + Y** opens the grid view, and pressing it again switches to the arc view
  (an on-screen monome grid and arc).
- **Menu + B** or **HOME** (Brick Pro) opens the Studio: script library
  (norns.community + nornslist), installs, params, modulators, songs, samples,
  pad binds.
- **Menu + A** goes back to plain norns.
- **Studio > USB** is for USB instruments and audio interfaces: sound in and out,
  levels, MIDI channels and tempo.
- **Power** turns the screen and LEDs off while audio keeps playing.

### Scripts and samples

- **Scripts:** install from Studio > Library.
- **Samples:** Studio > Samples shows a QR code and an address for uploading
  files over Wi-Fi. You can also copy files into `/Norns/audio` on the SD card.
- **maiden:** runs at `http://<device-ip>:5000` while norns is running.

### USB instruments

Plug the instrument in with a USB-C OTG adapter and a USB-A to USB-C cable: the
handheld has to be the USB host, and a plain USB-C cable may not settle that. On
the Brick and Brick Pro use the top port. Its sound goes into norns after a few
seconds and its MIDI works on port 1. Studio > USB shows whether it is seen and
has the settings. Sending norns' sound to the device is off at first. If the
device sends its USB input back out, both directions together can howl.

## What it changes on your device

- **Files:** only `Tools/tg5040/Norns.pak` and a `/Norns` folder on the SD card,
  which holds your settings, logs, audio, MIDI and the `norns-data.img`
  storage image.
- **The system:** nothing in NextUI or its system files is modified. norns runs
  from a read-only image inside the pak, and everything it mounts is removed when
  you quit.
- **Hardware:** LEDs, rumble and screen brightness change only while norns runs.
  NextUI restores its own settings when you return.
- **Network:** while norns runs, maiden (:5000) and the Studio's web side (:7777)
  are reachable on your local network without a password, as on a stock norns.

## Scripts and compatibility

The Studio's Library shows the official norns community script set by
default. Press START on its category grid to add the wider list: public
scripts on GitHub whose creators have chosen to keep them outside the
official set. There is no guarantee those are ready to run. Installed shows
everything on the device, whichever list it came from.

The architecture underneath is different from a Raspberry Pi norns, so
scripts with external requirements (SuperCollider plugins, helper programs,
other scripts they depend on) are adjusted when they are installed. This
healing is meant to be invisible and covers many cases. Because the platform
is open, some scripts written for the original norns may still not work as
expected here. Please open an issue to report one. If you find a fix, please
send a pull request so others can benefit.

## Uninstall

- **NextUI:** delete `Tools/tg5040/Norns.pak` and the `/Norns` folder.
- **PanicOS:** delete `Norns HH.sh` and `norns-hh/` from `roms/ports`.

## Known limits

- The original TrimUI Brick has not been tested on hardware.
- USB audio and MIDI have been tested on an RG35XX Pro with a simulated
  instrument, not with a real one, and not yet on a TrimUI.
- One USB audio device at a time.
- AirPlay input is not included.

## License

GPL-3.0 (see LICENSE). Third-party components and their licenses are listed in
THIRD-PARTY.md, and where to get the source is in SOURCE.md.

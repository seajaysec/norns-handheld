# norns-handheld

[monome norns](https://monome.org/docs/norns/) as a NextUI pak for the TrimUI
Brick and Brick Pro: real norns (matron, crone, SuperCollider, maiden) with a
gamepad-first host on top.

**Status: 0.1.0 pre-release.** Tested on a TrimUI Brick Pro. The original Brick
is supported but untested on hardware.

## Install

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
- **Power** turns the screen and LEDs off while audio keeps playing.

### Scripts and samples

- **Scripts:** install from Studio > Library.
- **Samples:** Studio > Samples shows a QR code and an address for uploading
  files over Wi-Fi. You can also copy files into `/Norns/audio` on the SD card.
- **maiden:** runs at `http://<device-ip>:5000` while norns is running.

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

## Uninstall

Delete `Tools/tg5040/Norns.pak` and the `/Norns` folder.

## Known limits

- The original TrimUI Brick has not been tested on hardware.
- USB audio interfaces are untested on the device.
- AirPlay input is not included.

## License

GPL-3.0 (see LICENSE). Third-party components and their licenses are listed in
THIRD-PARTY.md, and where to get the source is in SOURCE.md.

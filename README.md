# ANALMECH FM-1

Joke FM synth firmware for the **M-VAVE FM-1**, dressed as the AnalMech / AnalTool
plugins: riveted copper plate, toxic humour, ASCII-only screen.

Repo: <https://github.com/ShRekiSss/mech> · Release: <https://github.com/ShRekiSss/mech/releases/tag/v0.2>

![screen](analmech/docs/screen.png)

## Release

`releases/analmech-usb-0.2.fwsc` — USB build (no Bluetooth).

Flash it with [FirmWave](https://github.com/charlesvestal/fm1-firmwave) or
`tools/fm1_install.py`, in download mode (hold **REC** while switching the unit on).

```sh
FirmWave.exe firmware releases/analmech-usb-0.2.fwsc --yes
```

**Back up the unit first** — FirmWave `backup` writes a full flash image, and
`FirmWave.exe restore <backup.bin>` brings the stock firmware back.

## What's inside

- 2-operator FM voice: sine / triangle / saw / square, FM ratio, FM index,
  sub, percussive TOK, drive (soft / hard / fuzz / fold).
- **32 presets** — the eight originals (GUTDRONE, SKINFLUTE, BLOODPULSE, MUCUS,
  FARTPIPE, SKIN, COPPER, GOO) plus 24 new ones.
- Filter (LP / HP / BP / clean) with cutoff and resonance, ADSR envelope, glide,
  LFO with destination.
- FX: chorus, echo, reverb, drive, post cutoff.
- **16-step × 16-pattern sequencer**: note, accent, slide, gate, length, rate;
  record while playing, step entry, PLAY toggles, REC arms, long PLAY = panic.
- **Arpeggiator**: up / down / up-down / random, rate, octaves, tempo.
- **Ten pages**: SYNTH, OSC, FILTER, ENV, MOD, FX, SEQ, ARP, PATCH, ANAL TOOL.

Every physical button works: FX, SEL, ENV, LFO, EDIT, GLO (Bluetooth), HOME, SAVE,
ARP, SEQ, PLAY, REC, OCT-, OCT+; the encoders drive page parameters, SELECT
browses presets, SAVE writes settings and patterns to flash.

Page layout and knob map: [analmech/README.md](analmech/README.md).

## Build

```sh
.venv/bin/python tools/build.py analmech --no-ble    # USB build
.venv/bin/python tools/build.py analmech             # Bluetooth build
```

Host simulator (same app, no hardware):

```sh
.venv/bin/python tools/build.py analmech --host
./analmech/build/host/analmech_host analmech/tests/screens.txt analmech/build/shots
```

Tests: `screens`, `audio`, `persist`, `seq`, `midi`.

## Credits and licence

Built on [fm1-base](https://github.com/charlesvestal/fm1-base) and
[felucca-bsp](https://github.com/hugelton/felucca-bsp), MPL-2.0; see
[CREDITS.md](CREDITS.md), [DESIGN.md](DESIGN.md), [LICENSING.md](LICENSING.md)
and the base readme in [docs/fm1-base-README.md](docs/fm1-base-README.md).

This is a hardware adaptation in the *spirit* of the AnalMech / AnalTool plugins.
It is not a port and contains none of their code, preset bank or parameter set;
the 32 presets and the engine are original FM-1 content. Product names belong to
their owners.

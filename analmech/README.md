# ANALMECH

Joke FM synth for the M-VAVE FM-1, in the look of the AnalMech / AnalTool
plugins: riveted copper plate, toxic humour, ASCII-only screen.

## What's inside

- **2-operator FM voice** with sine / triangle / saw / square, FM ratio,
  FM index, sub, percussive "TOK", drive (soft / hard / fuzz / fold).
- **32 built-in presets** (extending the classic GUTDRONE, SKINFLUTE,
  BLOODPULSE, MUCUS, FARTPIPE, SKIN, COPPER, GOO).
- **Filter**: lowpass / highpass / bandpass / clean + resonance + cutoff.
- **ADSR** attack / decay / sustain / release, glide.
- **Modulation**: LFO rate / depth / destination.
- **FX**: chorus, echo, reverb, drive, cutoff.
- **16-step sequencer**: 16 patterns, accents, slides, gate, rate, length,
  record + overdub + step entry; PLAY toggles, REC arms, PLAY long-press
  panic; PATTERN selection; transport lights (PLAY green / REC red, STOP).
- **Arpeggiator**: UP / DOWN / UPDOWN / RANDOM, rate, octaves, tempo.
- **Pages**: SYNTH, OSC, FILTER, ENV, MOD, FX, SEQ, ARP, PATCH, ANAL TOOL.
- **Every button**: FX, SEL, ENV, LFO, EDIT, GLO (Bluetooth), HOME, SAVE,
  ARP, SEQ, PLAY, REC, OCT-, OCT+; every encoder drives page parameters;
  SELECT browses presets; SAVE persists settings + patterns to flash.

## Controls (page knobs)

On most pages the four/five knobs are page-specific; SELECT picks preset.
- SYNTH: RATIO INDEX GRIT DECAY SUB TOK
- OSC: WAVE1 WAVE2 FM-RATIO FM-LEVEL FM-INDEX GRIT
- FILTER: CUTOFF RESO FILTER DRIVE-TYPE DRIVE-AMT
- ENV: ATTACK DECAY SUSTAIN RELEASE GLIDE CUTOFF
- MOD: LFO-RATE LFO-DEPTH LFO-DEST
- FX: CHORUS DELAY REVERB DRIVE CUTOFF
- SEQ: STEP NOTE ACCENT SLIDE PATTERN LENGTH
- ARP: TEMPO RATE OCTAVES MODE RATE-DIV GATE
- PATCH: RATIO INDEX GRIT DECAY
- ANAL TOOL: HUM BLOOD FLIES CHINA?

## Build

```sh
.venv/bin/python tools/build.py analmech --no-ble      # USB build
.venv/bin/python tools/build.py analmech               # Bluetooth build (AC79 SDK)
```

Package: `analmech/build/analmech-usb.fwsc` / `analmech.fwsc`.
Install in download mode (hold REC while switching on) with FirmWave or
`tools/fm1_install.py`. Flash a full backup first.

Host simulator: `--host`, then `analmech/build/host/analmech_host
analmech/tests/screens.txt analmech/build/shots`. Tests: `screens`,
`audio`, `persist`, `midi`, `seq`.

Note: this is a joke hardware port; it is not a port of ANALMECH's
proprietary 241-program VST bank or its ~300 parameters. The 32 presets,
engine and page layout are original FM-1 adaptations in the plugin's spirit;
preset/UI names from the plugin are not reproduced.

Based on fm1-base + felucca-bsp, MPL-2.0.

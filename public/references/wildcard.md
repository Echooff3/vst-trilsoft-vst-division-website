# Wild Card (DIV-001, $13) — operating reference

Scratch-deck instrument for MIDI DJ controllers, tested with the Hercules DJControl Starlight. VST3 / CLAP / Audio Unit / macOS standalone.

## Setup

1. Run the installer (macOS 11+, universal, signed + notarized).
2. Put Wild Card on a MIDI track (in Ableton: Instruments → Plug-ins) and hit **LOAD!**. Load a WAV, MP3, AIFF, FLAC, OGG, or M4A.
3. Plug in the Starlight. The speech bubble confirms connection. The plug-in talks to the controller directly — no MIDI routing needed.
4. First launch asks for the activation code (purchase email + thank-you page). Paste it, hit Activate. Typing **ken sent me** unlocks it permanently.

## Capturing a take (Ableton)

Make an audio track with *Audio From* set to the Wild Card track and record on it (or resample / freeze and flatten). The plug-in's output is the scratched audio.

## Two decks, one controller

Two instances can share one Starlight: set one to **Deck A** and the other to **Deck B**. Each follows its own jog wheel, pads, and buttons; the crossfader cuts between them like a real mixer.

## Starlight controls

| Starlight | Does |
|---|---|
| Touch jog wheel + turn | Scratch (hold the record and move it) |
| Turn jog wheel edge | Nudge the record faster or slower |
| Shift + touch + turn | Search 4× faster |
| Play | Start / stop the motor |
| Cue | CDJ-style: playing → back to cue and stop; stopped → set cue here, or play while held when already at the cue |
| Shift + Play / Shift + Cue | Play from the cue / back to the start |
| Pads 1–4 (hot cue mode) | Set a hot cue, or jump to it; Shift + pad clears it |
| Crossfader | Scratch fader for this deck (see Fader, Curve) |
| Volume | Channel volume |
| Pitch slider | Motor speed within ± Pitch Range |
| Vinyl | Off: touching the wheel bends instead of grabbing the record |

## Mouse / trackpad / keyboard

- Scroll (mouse wheel or two-finger swipe) to scratch. The record releases ~0.1 s after scrolling stops.
- Click or drag the overview to move the playhead. Right-click a pad to clear it.
- Drag knobs (Shift for fine steps); double-click resets them.
- Standalone app: hold **Space** to cut the fader (in a DAW the space bar belongs to the host).

## Settings

- **Start / Brake** — seconds for the motor to reach speed / for the brake to stop it.
- **Smooth** — jog-tick smoothing, in multiples of the time between ticks. Lower is tighter but grainier.
- **Speed** — record travel per wheel turn (1.00x = a real 33⅓ rpm record).
- **Fader** — Off, normal, or Hamster (reversed).
- **Curve** — 0% is a smooth fade; 100% cuts in within the first 2% of fader travel.
- **Pitch Range** — bounds of the pitch slider's motor-speed range.

## Troubleshooting

- Controller not connecting: check the speech bubble in the plug-in window; unplug/replug the Starlight. No MIDI routing setup is needed — direct connection only.
- Paste not working in the activation box (host swallows ⌘V): use the **PASTE** control.
- Other controllers: only the Starlight is tested. For another controller, the user emails help@trilsoft.com with subject `Wild Card Mapper Request` plus name, make, and model.
- Pitch slider direction is a guess (top = slower) — not yet checked on real hardware.

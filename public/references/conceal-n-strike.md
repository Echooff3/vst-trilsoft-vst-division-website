# Conceal-N-Strike (DIV-002, $15 launch → $19) — operating reference

64-step turntablism sequencer. Every step programs both of a DJ's hands: how the record moves (CONCEAL, top half) and how the fader cuts it (STRIKE, bottom half). VST3 / CLAP / Audio Unit / macOS standalone. Out of the box it loads a built-in sample and demo routine — press play first and listen.

## Setup

1. Run the installer. It deploys all formats.
2. Drop it on an instrument track like a synth. It doesn't play notes from MIDI; it just needs a track. Hit play in the DAW and it runs. No DAW: the standalone runs on its own clock.
3. First launch asks for the activation code (purchase email + thank-you page). If the host swallows paste, use **PASTE**.

## Panel orientation

- **COMMAND CLOCK** — tempo, sync, step timing, swing, curve.
- **PAYLOAD** — the sample being cut.
- **SECTOR BANKS** — eight pages of eight steps (64 total).
- **CHANNEL STRIPS** — the eight steps on the current page. The red light marks the playing step.

## Command clock

- **Sync DAW / INT** — DAW follows host tempo and playhead (light reads HOST ROLL while the host plays). INT runs its own clock at MASTER BPM: hit PLAY/STOP, drag the readout, 20–300 BPM. Standalone: always INT; Space plays/stops.
- **STEP RES** — step length: 1/4 down to 1/32, plus triplets (1/8T, 1/16T) and dotted (1/8D, 1/16D).
- **SWING** — 50% to 75%, pushes every second step late.
- **XF CURVE** — shapes every STRIKE. Sharp curve = near-instant cuts; smooth = short fades.
- **Anchor CUE / RIDE** — CUE (default): every move placed so it never goes behind the cue point; forward moves start at the cue, pulls end there. RIDE: the record carries on from wherever the last move left it, back to the cue at the top of each loop.

## Payload

- Starts on the BUILT-IN "ahh". **LOAD** takes your own WAV, MP3, AIFF, FLAC, OGG, M4A; **BUILT-IN** goes back. **OUTPUT** sets the level.
- Click the waveform to set the **CUE** point (where every move works from). A new sample's cue goes where its sound starts. The 16 numbered slices are what DICE jumps between.
- **Sample edge** (past the sample ends): LOOP (default, back in at the start), BOUNCE (plays back the way it came), SILENT (dead air).

## Channel strips

- Each column is one step: top = CONCEAL (platter), bottom = STRIKE (fader).
- **CLICK PAD** opens the action chooser; **RIGHT-CLICK** cycles to the next action; **ESC** closes. Picking an action sets its knob to that action's default.
- Every pad has a knob; the readout shows the exact value (e.g. THROW 80%, 4 CUTS, SPIN 6.0X). Drag or up/down; Shift = fine steps; double-click = back to default.

### Conceal moves (platter)

FORWARD (speed 0.25×–2×), REVERSE (speed 0.25×–2×), BABY back-and-forth (throw 10–150% of a step), TEAR pull-back broken by a pause (split), SCRIBBLE shaking hand (tension, 6 Hz shake to 60 Hz buzz), DRAG slow-down (gentle to sudden brake), DICE jumps to one of 16 slices then plays on (slice), SPIN/BRAKE (left half brakes, right half spins back 2×–10×), HYDRO hydroplane (friction: slip-and-grip rate and depth).

### Strike cuts (fader)

OPEN (level), MUTE (bleed 0–20%), STAB short burst (gate 5–60% of step), CHIRP cut out the middle (pinch = gap width), TRANSFORM (2, 3, 4, 6, 8 cuts per step), FLARE (1, 2, 3 clicks), CRAB four-finger roll (roll speed, whole step or first quarter), FADE (left of center fades out, right swells in).

## Sector banks

64 steps across 8 pages; click a bank to see its eight steps. **FOLLOW** turns the page as the playhead moves.

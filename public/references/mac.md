# Mac (DIV-005, $20) — operating reference

Auto-drummer trained on punk, pop punk, and hardcore. Sibling to Bruno. He plays MIDI into the user's drum plug-in, locked to the host's tempo and bars, with a Rage paw that changes his face. Formats/installer: installer emailed with the license; macOS, Apple Silicon and Intel.

## Setup

1. Buy via the page's Buy Now button. The installer is emailed with the license (no public stable-installer link like the other plug-ins).
2. He makes no sound himself — route him into a drum plug-in (see Ableton/Logic below). Standalone app: Space starts and stops.
3. Play, Stop, and Fill are also one-shot triggers for Max for Live and MIDI mapping.

## Starting and stopping

- The play button starts him, or stops him at the next bar. Status reads STOPPED, COUNTING IN, PLAYING, or LAST HIT!
- **START WITH HOST** starts with the host transport (begins off).
- **SAME TAKE** plays the same performance every time. **NEW TAKE** rolls new dice on each start. **REROLL** picks new dice for the Same Take, and the project keeps them.

## Rage paw (Mac only)

How hard he gets pushed, 0–100%, starts at 35%. Low is cute: ghost notes, grooves as written. High is louder, more crashes, then a d-beat, then a blast. His face follows the knob (cute, grumpy, rage).

## Steering him

- **Mood pad** — CALM→FURIOUS across, SIMPLE→FANCY up. Readout is ANGER and FANCY. The puck picks grooves inside the Variation circle. Drag to move; double-click resets. Starts 50% across, 30% up. In Beatdown the pad shows breakdown patterns instead.
- **Sections** — eight: INTRO, VERSE, CHORUS, D-BEAT, TWO-STEP, BREAKDOWN, HARDCORE, PUNK. **PHRASE** is the bar in the phrase (goes orange during a fill). **FILL!** plays a fill now. Standalone: keys 1–8.
- **FILLS** — how often, starts at 35%. 0 = none; halfway = end of each phrase; top = FILL MANIA! **FILL!** fires one now (standalone: F).
- **VARIATION** — the pick circle, starts at 7%. 0 locks to the groove under the puck; higher widens the circle and adds ghost notes, extra kicks, looser timing.

## Beatdown

**BEATDOWN** latches breakdown mode: sidechain chugs trigger a kick plus a crash, crashes alternate. **C0** triggers it (standalone: B). Starts off.

- **THRESHOLD** starts at 30% — lower catches softer palm mutes.
- **HITS**: Single, Triplets from 28%, Quad Blast from 72%.
- **CHUGS / GROOVE / BOTH** (Both is the start). In Chugs, **SNARE** starts at 35%; otherwise the line reads PUCK PICKS THE BED.
- Patterns: HALF, AND, DOT, PUSH, WASH, BELL, CHINA, STEP, CALL, MOSH.
- Meter runs −60 to 0 dB, red above −12. **TRIG** flashes on each chug.

## Tempo and phrasing

- **HOST** follows the DAW; **SET** is the BPM box (40–300, Shift-drag for fine steps; hidden in standalone). Host is the start; box starts at 160.
- **HALF / NORMAL / DOUBLE** feel (Normal is the start).
- **BARS**: 4, 8, or 16 (8 is the start); fills land at the ends.
- **START**: NOW, next BEAT, or next BAR (Bar is the start). Section changes wait for the same choice.

## Keyswitches

C-1 start/stop, C#-1 fill now, D-1–A-1 sections 1–8, **C0 Beatdown** (wins over the bank). **FROM** is the lowest keyswitch (starts C-1). **CHANNEL**: ANY or 1–16. "Last heard" shows the last one.

## Output, kit, preview

- **CH** starts at 10. Velocity 0–200%, starts 100%. **MAP** remaps each drum; GENERAL MIDI puts it back.
- Port menu sends MIDI elsewhere as well as the host: HOST ONLY, VIRTUAL PORT "Mac", or a device. Host only is the start.
- **The take**: film strip records everything; **DRAG ME** drops it in the DAW as a MIDI clip; CLEAR empties it.
- **Preview kit**: OFF or DRUMS. Off in a DAW; Drums in the standalone. Slider is preview volume (−36 to +6 dB, starts −3).

## Ableton Live / Logic Pro

Same pattern as Bruno: Live won't host third-party plug-ins in the MIDI-effect slot — use the Max for Live device in front of the drums, or two tracks (drums' MIDI From = Mac track, monitor In). Logic: AU in the MIDI FX slot of a drum track.

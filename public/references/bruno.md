# Bruno (DIV-004, price TBA) — operating reference

Auto-drummer. He plays MIDI into the user's drum plug-in (EZdrummer, Superior Drummer, GetGood, Battery, Drum Rack…), locked to DAW tempo and bars, in phrases with fills and eight sections called from keyswitches. Every bar he plays drags out as a MIDI clip. VST3 / CLAP / Audio Unit / Max for Live / macOS standalone.

## Setup

1. Run the installer. It drops every format plus the Max for Live device.
2. Bruno makes no sound himself — route him into drums (see Ableton/Logic below). No DAW: the standalone plays him through its preview kit (The Aasimonster by DrumGizmo.org, CC BY 4.0; kit OFF in a DAW).
3. First launch asks for the purchase-email code (`BRUN-XXXX-XXXX-XXXX-XXXX`).

## Starting and stopping

- The big button starts him; press again and he finishes on the next downbeat with a crash. **START WITH HOST** starts him with the DAW transport. Stopping the DAW always stops him. Standalone: Space starts/stops.

## Steering him

- **Mood pad** — left→right calm→furious, bottom→top simple→fancy. Each dot is a groove from the section; he plays the nearest. Moves land on the next bar. Double-click resets the puck.
- **Sections** — eight, INTRO to BREAKDOWN. Click one; it blinks until the next bar, then he's there. With FILLS up, he fills into it. PHRASE shows phrase position. Standalone: keys 1–8.
- **FILLS** — 0 = none; a little = short end-of-phrase fill; halfway = full bar there + short one halfway; more = every other bar; full = FILL MANIA (every bar a fill). **FILL!** fires one now (standalone: F).
- **VARIATION** — 0 = library as written. Higher = looser timing/velocity, ghost notes, extra kicks, open hats, swapped crashes. **SAME TAKE** repeats one performance (bounce matches); **REROLL** deals a new one; **NEW TAKE** rolls fresh dice every start.
- **Phrasing** — BARS: 4, 8, or 16 per phrase. START: wait for next BAR or BEAT, or NOW. TEMPO: HOST follows the DAW; SET is draggable; HALF / DOUBLE play half/double time.

## Beatdown (new in 0.1.1)

**BEATDOWN** latches breakdown mode: sidechain chugs trigger a kick plus a crash, crashes alternate. In Beatdown the mood pad shows breakdown patterns instead.

- **THRESHOLD** (starts 30%) — lower catches softer palm mutes. **HITS**: Single, Triplets from 28%, Quad Blast from 72%. **CHUGS / GROOVE / BOTH** (Both is the start); in Chugs, **SNARE** starts at 35%, otherwise the line reads PUCK PICKS THE BED.
- Meter −60–0 dB (red above −12); **TRIG** flashes on each chug. Patterns: HALF, AND, DOT, PUSH, WASH, BELL, CHINA, STEP, CALL, MOSH.

## Keyswitches

C-1 start/stop, C#-1 fill now, D-1–A-1 sections 1–8, **C0** Beatdown (wins over the movable bank; standalone: B). FROM and CHANNEL move them; "last heard" shows the last one (catches octave mistakes). All other notes pass through.

## Output and mapping

- **CH** = output channel (10 for drums). Percentage scales velocity. The box beneath copies the MIDI to a port: IAC bus, drum machine, or VIRTUAL PORT "Bruno" (seen by other apps as an input). The light flashes on MIDI out.
- **MAP** sets each drum's output note (General MIDI default; GENERAL MIDI restores). Drag a note or click ‹ ›.
- **The take**: every bar lands on the film strip by DAW bar; replaying a bar replaces it. Drag **DRAG ME** onto a track → MIDI clip starting at its first bar, with output notes + channel. CLEAR empties the strip.

## Ableton Live

Live won't host third-party plug-ins in the MIDI-effect slot: use the Max for Live device in front of the drums (**OPEN BRUNO** shows the window; PLAY/STOP/FILL! work without it). No Max for Live: Bruno on one track, drums on another (drums' MIDI From = Bruno track, monitor In).

## Logic Pro

The AU is an instrument and a MIDI processor: put it in the **MIDI FX** slot of a drum track. Keyswitches go in the MIDI region (C-1 and friends follow the song).

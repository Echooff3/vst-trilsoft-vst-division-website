# MIDI Fart Sniffer (DIV-003, Free) — operating reference

Groove browser for drum MIDI. Point it at a folder; click a groove and it plays the user's drum plug-in, locked to host tempo and bar; drag keepers onto a track. VST3 / CLAP / Audio Unit / Max for Live / macOS standalone.

## Setup

1. Run the installer. It drops every format plus the Max for Live device.
2. Get a free key via the Get Free Key form on the page (email only used to send the key, stored hashed). First launch asks for it (`FART-XXXX-XXXX-XXXX-XXXX`).
3. It makes no drum sound itself — route it into drums (see Ableton/Logic below). No host: the standalone sniffs on its own with its preview kit and can send MIDI out a port.

## Dumpster, sniffing, the card

- **DUMPSTER** is the folder on show. ▲ goes up a folder, OPEN picks another. Type to search names. **FAVES** holds every starred groove from any folder.
- **Sniff**: click a groove (with AUTO on) and it plays; click again to stop. The next one carries on from the same beat of the bar, so a whole folder stays in time. Stopping the DAW stops it. Standalone: Up/Down sniff next/previous.
- **The card**: lanes are drums with General MIDI names; hits puff as the playhead passes. Click a lane name to mute that drum; click lanes or the slime tube to jump. The star faves the groove.

## Tempo

HOST follows the DAW. FILE uses the groove's own tempo (or a "126BPM" in its name). SET is draggable. TIME plays half/double. LAUNCH waits for the DAW's next beat or bar then locks; NOW starts at once, free-running.

## Output and drag-to-track

- **CHANNEL** puts every note on one channel; FILE leaves them as the groove wrote them. VELOCITY scales 0–200%. **ALSO SEND TO** copies MIDI to a port: IAC bus, drum machine, or VIRTUAL PORT (seen by other apps as "MIDI Fart Sniffer").
- **Drag** the DRAG ME banner (or any groove) onto a track in Live, GarageBand, or Logic → lands as a MIDI clip. The file, not the edit: lane mutes, channel, velocity stay in the plug-in.
- **PREVIEW KIT** starts OFF in a DAW (the user's drums are the sound). DRUMS = small kit for a quick listen; FARTS = exactly what it says.

## Ableton Live

Live won't host third-party plug-ins in the MIDI-effect slot: use the Max for Live device before the drums (**OPEN THE DUMPSTER** shows the window; **RIP IT** / **HOLD IT** start/stop without reopening). No Max for Live: sniffer on one track, drums on another (drums' MIDI From = sniffer track, monitor In).

## Logic Pro

The AU is an instrument and a MIDI processor: put it in the **MIDI FX** slot of a drum track. Notes the user sends in pass straight through.

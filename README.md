# Reflex Hammer

A browser-based **Web MIDI** SysEx editor and controller for the **Lexicon Reflex** digital effects processor.

▶︎ **Live app:** https://plentyofnames.github.io/reflex-hammer/

Move a slider and the change is sent to the Reflex in real time over MIDI SysEx. Read any of the unit's registers into the editor, audition them, and save your edits back to the user registers.

## Features

- Full parameter control for all eight Reflex algorithms (Hall, Plate, Flanger, Multi-Taps, Resonator, Inverse, Gate, Chorus) with live SysEx parameter sends.
- Physical-unit readouts (ms, Hz, %, seconds, semitones, note values…) alongside the raw display values.
- **Read** any register (1–128) into the editor without disturbing the live sound.
- **Switch to Register** — recall a register on the unit (changes the live effect) and load it into the editor.
- **Save** to the 16 user registers (113–128), with an optional auto-switch to the saved slot.
- A couple of PCM 70-flavoured starting points: **Tiledish Room** and **Resonant Corn** — loving approximations, not the real thing.

## Requirements

- A **Web MIDI–capable browser**: Chrome, Edge, or Opera. (Safari and Firefox do not support Web MIDI.)
- A MIDI interface connected to the Reflex's MIDI In/Out. To read data back, the Reflex's internal MIDI output jumper must be set to MIDI OUT (not THRU).

## Usage

1. Open the live app and allow MIDI access when prompted.
2. Select your MIDI Output, MIDI Input, and the Reflex's MIDI channel.
3. Choose an algorithm and move the sliders — changes are sent live to the active setup.
4. Use **Read** / **Switch to Register** to pull settings from the unit, and **Save** to store to a user register (113–128).

> **Note:** editing parameters only changes the unit's *active* setup, which is volatile. Use **Save** to write to a user register, or the edits are lost when you change registers or power off.

## Disclaimer

Unofficial and not affiliated with Lexicon or HARMAN. "Lexicon" and "Reflex" are trademarks of their respective owners. No manuals or documentation are included in this repository.

## License

MIT — see [LICENSE](LICENSE).

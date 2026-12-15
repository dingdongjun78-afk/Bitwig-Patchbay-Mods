# Arranger: MIDI Bounce

A Patchbay mod for Bitwig Studio. With one shortcut, it records the note output of a track into a new instrument
track. The output is taken after the track's note FX, such as Bitwig's Arpeggiator or third-party MIDI plug-ins.

## How to use

1. Select the part to bounce: drag a time range on the track, or click its clip(s).
2. Run **MIDI Bounce: Record Selection to New Track**. Assign a shortcut in Settings > Shortcuts, category
   "MIDI Bounce (dingdongjun)".
3. A new instrument track is created right below the track. If the track is in a group, the new track goes into the
   same group. Its note input is set to the track, it is armed, and the part is recorded. Recording starts at the
   part's start and stops at its end.

## After the bounce

- Record and arm are turned off.
- The loop (on/off and range) and the play start position are put back as they were.
- Punch in/out are left off.
- The Play menu's pre-roll setting is not changed.

## Notes

- Instrument-internal arpeggiators (for example Omnisphere's own ARP) are not note output and can't be recorded this
  way. Use the plug-in's own capture feature.
- The recorded clip can end a few milliseconds after the part's end. The notes themselves end at the part's end.
- Recording by hand on a track made by MIDI Bounce may start without Bitwig's pre-roll.

## Requirements

- Framework: Actions and Menus (action-menu-composition-framework 0.8.0-dev.1 or later)
- Bitwig Studio 6.1.7 (Windows)

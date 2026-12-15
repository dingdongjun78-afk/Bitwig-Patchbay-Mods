# Bitwig Patchbay Mods

Workflow improvements for Bitwig Studio, as mods for [Patchbay](https://github.com/shaboogen-dev/Patchbay).

Author: dingdongjun. Built and tested on **Windows 11, Bitwig Studio 6.1.7 (Windows x64), Patchbay BML 0.36.0-dev.17**.

## Why I made these mods

They focus on improving the workflow rather than adding new features.

I worked on bringing the Ableton Live behaviors I like into Bitwig, and on making Bitwig's vague behaviors clear and easy to tell apart.
Along the way, I also fixed things I didn't like in both DAWs.

They reflect a lot of my personal taste and opinions, so they may not suit everyone.
However, if our tastes align, you'll be satisfied with them.

Many thanks to shaboogen, who made Patchbay, and to kalifrn, who made Superpowers.


## Mods

| Mod | What it does | Needs |
|---|---|---|
| **Note Editor: Laser Beam & Note** (`cursor-note-laser`) | When this feature is enabled, the cursor bar in normal cursor mode turns into a laser beam. Looking just like Darth Vader's lightsaber, it makes it much easier to see your exact position. Additionally, when you play your MIDI controller, note graphics appear right at the laser beam cursor. You can also scan up and down the MIDI editor simply by playing MIDI notes. To do step-input sequencing while holding down keys, press >. You can change this shortcut under 'Insert Held Notes and Advance' Works only in the MIDI editor and does not work in the audio editor.| Framework: Actions and Menus |
| **Editor: Cursor Follows Playhead** (`cursor-follow-playhead`) |Keeps the note editor's laser at the play start position (the blue arrow). Works only when the note editor is showing the track's arranger timeline Mode (Track mode), not a Clip Launcher mode | Laser Beam & Note |
| **Editor: Zoom to Clip (`editor-zoom-to-clip`)** | Click an arranger clip (MIDI or audio), on its header or anywhere in its body: the editor zooms so that exactly that clip, from start to end, fills it, and the neighbouring clips on either side are not shown. Made for a second-screen editor in track mode. | - |
| **Editor: New Notes Use Grid Length (`editor-note-grid-length`)** | A note made by double-click in the note editor is always one grid step long, as Bitwig's user guide says. Bitwig actually remembers, per track, the length of the last note you resized and gives every new note that length, so after shortening a note to 1/16, new notes stayed 1/16 even on a 1/8 grid. Now new notes follow the grid from the very first double-click. Dragging sideways while making a note still sets its length, and velocity is untouched. | - |
| **Track: Double-Click Rename** (`double-click-rename`) | Double-click a track header name or mixer channel name to rename it (like Ctrl+R).You can break free from bad habits in Ableton Live & Bitwig | - |
| **Arranger: Mute Time Selection (`arranger-mute-time-selection`)** | Select a time range over clips in the arranger and press 0 (Toggle Active): the clips are split at the range's edges and only the part inside is deactivated, just like in Ableton Live. Uses Bitwig's own Split (Ctrl+E) and Toggle Active, so the result is exactly the same as doing it by hand. Works on audio and note clips. Pressing 0 again turns the part back on (the clips stay split); Ctrl+Z undoes the split too. With no time range selected, 0 works as before. ***Handy if you are used to Ableton Live's way of muting part of a clip.*** | - |
| **Global Transpose (`global-transpose`)** | A **Global Transpose** button in the top toolbar, next to the transport buttons. Its menu transposes every arranger clip in the project (audio and note clips) by +1 / -1 semitone or +1 / -1 octave, in one undo step, using Bitwig's own clip transposition. **Now +N** at the top shows how far the project has been transposed; **Back to original** returns to the starting pitch in one step; **Set current as original** makes the current state the new starting point. **Exclude tracks** lists every track (groups as submenus): ticked tracks are left alone. With Superpowers Freeze: frozen tracks are transposed too, but unfreezing brings back the pitch from before the freeze, so freeze tracks once their pitch is final! | - |
| **Automation: Remote Control Names** (`automation-lane-names`) | Fixes automation lanes that don't show your macro knob names (Kontakt, Omnisphere and others): the lane shows the name you gave the remote control (macro knob), e.g. "Dynamic (CC11)" instead of "CC11". Display only. | - |
| **Device: MEMO** (`device-memo`) | Adds a MEMO-XL device: a big notepad inside the device chain, saved with the project. Its window button opens a bigger memo.Type anything you want, such as instrument keyswitches, settings,Idea or song lyrics. | - |
| **Editor: Wheel & Alt Velocity** (`editor-wheel`) | Same as in Ableton Live: Shift + mouse wheel scrolls sideways, Alt + mouse wheel zooms vertically, and holding Alt while dragging a note changes its velocity. | - |
| **Automation: Snap Time Selection (`automation-snap-time-selection`)** | +++ This mod fixes the unclear snap edges you get when dragging a range on an Bitwig's automation lane.+++ Drag over an empty spot of an automation lane with the pointer tool: the time selection snaps outwards to the grid, so every grid cell the drag touches is included (Bitwig's own snapping only pulls the edges to the nearest line, which can shrink the selection). Follows the current grid, triplets included. Hold Shift while dragging to keep the exact range.(Shift+drag = snap off) | - |
| **Automation: No Automation Clips (`automation-no-clip-automation`)** | Alt+click / Alt+drag on an arranger automation lane no longer creates an automation clip (the highlight preview is gone too), so automation always stays track automation. Alt+drag curve editing and all other automation tools work as before. Existing clip automation is left untouched. *** Highly recommended if you would rather not use clip automation at all; pairs well with Auto Flatten Clip Automation.*** | - |
| **Automation: Auto Flatten Clip Automation (`automation-auto-flatten`)** | Mouse Clicking an automation clip on the arranger turns it into track automation right away, using Bitwig's own Flatten as Track Automation (Ctrl+Shift+G), so the result is exactly the same. Handy for saved clips, whose automation comes back as automation clips: one click and it is track automation again. Ctrl+Z brings the automation clip back and it stays. *** Highly recommended if you would rather not use clip automation at all; pairs well with No Automation Clips.*** | - |
| **Arranger: MIDI Bounce** (`midi-bounce`) | Records a track's note output (after its note FX, such as Bitwig's Arpeggiator or third-party MIDI plug-ins) into a new instrument track with one shortcut. Select a part by dragging a time range on the track or by clicking its clip(s), then run 'MIDI Bounce: Record Selection to New Track' (assign a shortcut under 'MIDI Bounce (dingdongjun)'). A new instrument track is created right below the track, inside the same group if there is one. Its input is set to the track, it is armed, and only the selected part is recorded; recording starts at once and stops at the part's end. Afterwards record and arm are turned off, the loop and play start position are put back, and the pre-roll setting is left untouched. Instrument-internal arpeggiators (e.g. Omnisphere's ARP) can't be recorded this way. | Framework: Actions and Menus |

## Install

1. Download the mod's ZIP from [Releases](../../releases).
2. In Patchbay, click **Add Mod...** and choose the ZIP.
3. Tick the mod (and the mods it needs), then **Load**.

Each folder in this repository holds the mod's `mod.json` and `README.md`.

## Notes

- Provided as is. These mods are not actively maintained and will not be updated for newer Bitwig versions.


- Bitwig Studio 6.1.7 on Windows only. Other Bitwig versions need an update of the mod.
- These mods are not affiliated with Bitwig GmbH.

## License

MIT

# Editor: New Notes Use Grid Length

A note made by double-click in the note editor (or a click with the pen tool) is always **one grid step long**.

Bitwig's user guide says a new note gets the length of the beat grid, but Bitwig actually remembers, per track, the
length of the last note you resized (dragging a note's start or end) and gives every new note that length. So after
shortening a note to 1/16, new notes stay 1/16 even with a 1/8 grid. This mod makes new notes follow the grid again.

- Dragging while you make a note still sets its length as usual.
- Velocity is untouched (Bitwig still uses the last velocity you set).
- Nothing is changed in the project: the track's remembered length is simply not used for new notes.

0.1.1: tested by the user on Bitwig 6.1.7 (2026-12-08).

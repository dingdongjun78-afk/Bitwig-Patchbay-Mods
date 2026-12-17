# Global Transpose

A **Global Transpose** button in the top toolbar, next to the transport buttons. Its menu transposes every arranger
clip of the project (note and audio clips) in one undo step, using Bitwig's own clip transposition.

- **+1 / -1 semitone**, **+1 / -1 octave**: the menu closes after the change.
- **Now ...**: the top line (in large type) shows how far the project has been transposed with this menu.
- **Back to original (...)**: undoes that amount in one step.
- **Set current as original**: makes the current state the new original (the counter goes to 0, the clips stay as
  they are).
- **Exclude tracks**: every track as a checkbox (groups as submenus, with a "(whole group)" row). Ticked tracks are
  left alone. The menu stays open, so several tracks can be ticked in a row.

Only mouse clicks run the rows (Space / Enter in the menu are ignored).

Known limits:
- The counter and the ticks are kept while Bitwig runs; they are not saved with the project.
- The counter only follows this menu. Undo (Ctrl+Z) or transposing clips another way does not change it; use
  **Set current as original** if it gets out of step.
- With Superpowers Freeze: transposing works on frozen tracks too, but unfreezing brings back the clips' pitch from
  before the freeze, so the track can end up out of tune with the rest. Freeze tracks once their pitch is final.

Built for Bitwig 6.1.7 (Windows).

# Arranger: Mute Time Selection

Select a time range over clips in the arranger and press **0** (Toggle Active): only the part inside the range is
deactivated, as in Ableton Live. Clips are split at the range's edges when needed. Works on audio and note clips.

Stock Bitwig needs **Split** (Ctrl+E) first. This mod runs Bitwig's own Split for you, then Bitwig's own
Toggle Active on all the clips in the range.

- **Mixed ranges:** if some parts inside the range are already off, the whole range goes off (instead of each part
  flipping). If everything in the range is already off, pressing 0 turns it all back on.
- Works on parts that were split before, too (even when the range sits exactly on existing clip edges).
- The clips stay split; Ctrl+Z undoes the split too.
- With no time range selected, 0 works as before.

- Pressing 0 again on the same range flips the whole range again (on / off), also right after a split.

Known limit:
- Right after starting Bitwig, if the very first thing you do is 0 on a range that sits exactly on existing clip
  edges, nothing happens that one time. Any other toggle first makes it work.

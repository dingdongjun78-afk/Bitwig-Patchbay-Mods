# Note Editor: Laser Beam & Note (0.1.3)

Author: dingdongjun. Built against Bitwig Studio 6.1.7, Windows x64. Needs the Actions and Menus framework
(Patchbay ticks it for you).

## What it does

1. **Note graphic in the normal cursor tool.** While you play a MIDI keyboard in the note editor, the laser
   graphic that step input draws at the cursor shows the notes you hold. Releasing a key hides it. Nothing
   is inserted and the cursor does not move. Double-click note editing and the arranger playhead work as usual.

2. **Step insert action.** The mod adds the Bitwig action **Insert Held Notes and Advance**. Hold MIDI keys and
   run the action: the held keys are inserted as notes at the cursor and the cursor moves one grid step.
   Run it again while the keys are still held and the notes grow by one grid step each time (one long note,
   not split notes); they are written when you release the keys, like Ableton Live's step input.
   Give the action a key in Bitwig's Settings > Shortcuts (search "Insert Held"); it is also in the Commander.

## Install

Patchbay > **Add Mod...** > choose `cursor-note-laser-0.1.3.zip`. Tick **Note Editor: Laser Beam & Note** (this also ticks
the Actions and Menus framework), close Bitwig, then press **Load**. It only works on Bitwig Studio 6.1.7 (Windows x64).

## 한국어 요약

- 일반 커서 도구에서도 MIDI 건반을 누르는 동안 커서 옆에 노트 그래픽이 나옵니다. 건반을 떼면 사라지고, 노트 입력이나 커서 이동은 없습니다.
- "Insert Held Notes and Advance" 액션: 건반을 누른 채 실행하면 눌린 노트가 커서 위치에 입력되고 커서가 그리드 한 칸 이동합니다. 건반을 계속 누른 채 반복하면 한 칸씩 이어진 하나의 노트가 됩니다. 단축키는 Settings > Shortcuts에서 원하는 키로 지정합니다.
- 설치: Patchbay에서 **Add Mod...** 로 `cursor-note-laser-0.1.3.zip`을 추가하고 `Note Editor: Laser Beam & Note`를 체크합니다(Actions and Menus 프레임워크도 같이 체크됩니다). Bitwig를 닫은 상태에서 **Load**를 누릅니다. Bitwig Studio 6.1.7(Windows x64)에서만 동작합니다.

## 0.1.3

Fixes the held-note graphic shrinking to a quarter of its width. After notes were extended with Insert Held Notes and
Advance and then taken back with the left arrow key while the keys were still held, every later key press in that clip
showed a narrow graphic until another clip was opened. Releasing the last key (and running the action) now puts the
graphic back to its normal width, as Bitwig's own step input does.

## 0.1.2

Fixes a single click on an arranger clip losing its selection (the Inspector showed the clip for a moment, then
switched away) while a note or audio editor was showing, for example on a second screen. This was there since 0.1.0;
dragging a clip was not affected, which hid it. Two changes:

- The audio editor's step input controller is no longer switched on (the laser graphic only needs the note editor's).
- When the note editor's controller attaches to a clip, it no longer marks the editor as "step input active" unless the
  step input tool is selected. That mark moved the focus to the editor.

## 0.1.1

Adds a guard against a crash found on 2026-11-28: a MIDI key event reaching a step input controller that had already
been taken apart could bring down the whole app (NullPointerException on the GUI event thread). Such a controller
now simply counts as switched off instead.

## Notes

Experimental. It patches Bitwig's own classes and is tied to Bitwig 6.1.7; after a Bitwig update it has to be
rebuilt against the new version.

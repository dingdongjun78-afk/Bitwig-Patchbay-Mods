# Editor: Cursor Follows Playhead (0.3.9)

Author: dingdongjun. Built against Bitwig Studio 6.1.7, Windows x64, BML (Patchbay) 0.36.0-dev.17.

**Requires the mod "Note Editor: Laser Beam & Note"** (id `cursor-note-laser`, 0.1.2 or later). Without it there is no
laser in the note editor and this mod does nothing.

## What it does

The laser in the note editor stays at the play start position (the blue arrow in the ruler). When the arrow moves, the
laser moves with it. Handy with the arranger on one screen and the editor on another. It follows when the arrow is
moved, not continuously during playback. "Insert Held Notes and Advance" (from Laser Beam & Note) then inserts at the
arrow, and holding keys while pressing it repeatedly makes the held notes longer.

Only the laser's position is changed, not Bitwig's editor cursor, so the editor does not take the focus: a single click
on an arranger clip still selects it and shows it in the Inspector.

## Scope and known issues

- Note editor in track mode only. Clip mode and the audio editor are not handled.
- Dragging a note longer or shorter can move the laser.

## Changes

- 0.3.9: right after a clip header click (note editor not active), Insert Held Notes and Advance no longer makes the laser go back and forth on one spot: the laser stays where it advanced and the play start arrow moves there.
- 0.3.8: pressing a key no longer scrolls the note editor to an old editor cursor position; it shows the laser.
- 0.3.7: after a click on a clip header (also coming from an audio clip), the laser shows at once; before, a plain
  cursor showed until the note editor was clicked.

## Install

Patchbay: "Add Mod..." with this ZIP (or copy the `cursor-follow-playhead` folder into Patchbay's `mods` folder), tick
it together with Note Editor: Laser Beam & Note, then Load.

## 한국어 요약

- **"Note Editor: Laser Beam & Note" mod가 꼭 필요합니다**(0.1.2 이상). 함께 체크해서 쓰세요.
- 미디 에디터의 레이저가 파란 화살표(재생 시작 위치)를 따라갑니다. 화살표를 옮기면 레이저도 같은 곳으로 옵니다. 듀얼 모니터(어레인저/에디터)에서 편합니다. 재생 중에 계속 따라가는 기능은 아닙니다.
- Insert Held Notes and Advance가 화살표 위치에 입력되고, 건반을 누른 채 여러 번 누르면 노트가 길어집니다.
- Bitwig 편집 커서는 건드리지 않아 클립 원클릭(인스펙터 표시)이 그대로 동작합니다.
- 범위: 미디 에디터 트랙 모드만. 클립 모드와 오디오 에디터는 지원하지 않습니다.
- 0.3.7: 클립 헤드를 클릭했을 때(오디오 클립에서 넘어올 때 포함) 에디터를 클릭하기 전까지 레이저 대신 일반 커서가 보이던 문제를 고쳤습니다.
- 0.3.9: 클립 헤드를 클릭한 직후(에디터가 비활성일 때) Insert Held Notes and Advance로 진행하면 레이저가 한 자리에서 앞뒤로 오가던 문제를 고쳤습니다. 레이저는 진행한 자리에 남고 재생 시작 화살표도 그리로 옵니다.
- 0.3.8: 건반을 누를 때 에디터 화면이 예전 편집 커서 위치로 이동하던 문제를 고쳤습니다(레이저 위치를 보여 줌).
- 알려진 문제: 노트를 드래그해 늘이거나 줄이면 레이저가 움직일 수 있음.
- Bitwig 6.1.7 Windows, Patchbay(BML) 0.36.0-dev.17 기준으로 만들었습니다. 다른 버전에서는 동작하지 않을 수 있습니다.

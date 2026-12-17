# Automation: Remote Control Names (0.5.1)

Author: dingdongjun. Built against Bitwig Studio 6.1.7, Windows x64, BML (Patchbay) 0.36.0-dev.17. No other mod is needed.

## What it does

When a remote control (a macro knob of a device or preset) has been renamed and is mapped to a parameter, that
parameter's automation lane shows the remote control's name, with the parameter's own name in brackets:
`Dynamic (CC11)` instead of `CC11`. Renaming the knob updates the lane at once; clearing the knob's name brings the
original name back. If several renamed knobs control the same parameter (a preset macro mapped to a knob inside it),
the outermost one is used. Names in any language work.

Only the displayed name changes. The automation, the parameter and the project file are not touched; untick the mod
and the lanes show the original names again.

## Notes

- A lane follows every knob mapped to its parameter, named or not: renaming a knob later (for example a plug-in's
  factory macro whose lane is already in the arranger) shows at once. A lane that was on screen before its knob was
  mapped at all may keep the old name until it is shown again (fold and unfold the track's automation).
- 0.2.1: the editor's lane menu (the automation/expression lane picker) no longer freezes. Bitwig asks for over
  10,000 parameter names at once there; knobs are now looked up through an index instead of one by one.
- 0.2.2: renamed knobs on plug-in parameters (Kontakt's CC11, for one) show again after a project is reopened.
  A plug-in can take a while to load; its lanes and the knobs are now matched by device and parameter id
  before it has loaded.
- 0.2.3: lanes made before a knob was renamed (Pianoteq's factory macros, for one) now follow a later rename.
- 0.4.0: lanes with a value box at the right of their header (an index or list parameter, such as a Note FX
  Selector's or a keyswitch's "Index") no longer make the track header jump wider when a long value or a long knob
  name shows. On those lanes the first line keeps the parameter's own name (`Index`) and the second line, where Bitwig
  shows the device path, shows the knob's name (`Keyswitch`) instead; that line makes room for the value box the way
  the device path does. A lane whose knobs have no name shows no second line.
- 0.5.0: on those lanes the value box now follows automation edits while you drag. Dragging a point or a segment
  up or down, or dragging a time selection up or down (Offset Time Range), shows the item under the drag in the box
  at once; after the release the box keeps it until the real value changes (playback, another edit). Only the box
  changes; the parameter itself is not touched. Not yet: tall lanes that show the whole list as buttons, and the
  Scale / Shear modes of a time selection.
- 0.5.1: dragging a time selection up or down on those lanes also shows the item name in a bubble next to the
  mouse, like Bitwig's own bubble when you drag a point or a segment.
- Bitwig Studio 6.1.7 (Windows x64) only. After a Bitwig update the mod has to be rebuilt against the new version.

## 한국어 요약

- 리모트 컨트롤(장치·프리셋의 매크로 놉) 이름을 바꿔 두면, 그 놉이 가리키는 파라미터의 오토메이션 레인에 그 이름이 보입니다. 예: `CC11` 대신 `Dynamic (CC11)`.
- 놉 이름을 바꾸면 레인 이름도 바로 바뀌고, 놉 이름을 지우면 원래 이름으로 돌아갑니다. 영어·한글 모두 됩니다.
- 여러 겹으로 연결된 경우(프리셋 매크로 → 안쪽 장치 놉) 가장 바깥쪽 이름을 씁니다.
- 화면 표시만 바뀝니다. 오토메이션 데이터와 프로젝트 파일은 건드리지 않으며, mod를 끄면 원래대로 보입니다.
- 레인은 그 파라미터에 연결된 놉을 이름이 있든 없든 따라갑니다. 공장 상태 매크로 놉의 레인을 먼저 올려 두고 나중에 놉 이름을 바꿔도 바로 반영됩니다. 다만 놉이 아예 연결되기 전부터 떠 있던 레인은, 오토메이션을 접었다 펴면 새 이름이 보입니다.
- 0.2.1: 미디 에디터의 레인 선택 메뉴가 멈추던 문제를 고쳤습니다(메뉴를 열 때 이름을 1만 개 넘게 한꺼번에 물어보는데, 이제 놉을 하나씩 뒤지지 않고 바로 찾습니다).
- 0.2.2: 프로젝트를 저장하고 다시 열면 플러그인 파라미터(Kontakt CC11 등) 레인의 놉 이름이 사라지던 문제를 고쳤습니다. 플러그인이 다 로드되기 전에도 장치와 파라미터 ID로 놉을 찾습니다.
- 0.2.3: 놉 이름을 바꾸기 전에 올려 둔 레인(피아노텍 공장 매크로 등)도 나중에 바꾼 이름을 따라갑니다.
- 0.4.0: 헤더 오른쪽에 값 상자가 있는 레인(Note FX Selector·키스위치의 `Index` 같은 목록 파라미터)에서 값이나 놉 이름이 길어질 때 트랙 헤더가 들쑥날쑥 넓어지던 문제를 고쳤습니다. 이런 레인은 첫 줄에 원래 파라미터 이름(`Index`), 둘째 줄(원래 장치 경로가 나오던 자리)에 놉 이름(`키스위치`)이 나옵니다. 둘째 줄은 경로처럼 값 상자에 자리를 내주며 줄어듭니다. 놉 이름이 없으면 둘째 줄은 비어 있습니다.
- 0.5.0: 이 레인의 값 상자가 오토메이션을 끄는 동안 따라 바뀝니다. 점·구간을 위아래로 끌거나, 영역을 잡고 위아래로 끌면(Offset Time Range) 상자에 그 키스위치가 바로 나오고, 놓은 뒤에도 실제 값이 바뀔 때(재생, 다른 편집)까지 그대로 보입니다. 상자 표시만 바뀌고 파라미터 자체는 건드리지 않습니다. 아직 안 되는 것: 목록이 버튼으로 다 펼쳐지는 높은 레인, 영역의 Scale·Shear 모드.
- 0.5.1: 영역을 잡고 위아래로 끌 때도, 점·구간을 끌 때처럼 마우스 옆 말풍선에 키스위치 이름이 나옵니다.
- Bitwig Studio 6.1.7(Windows x64) 전용입니다.

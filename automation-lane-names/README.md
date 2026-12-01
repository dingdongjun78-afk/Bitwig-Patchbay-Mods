# Automation: Remote Control Names (0.2.0)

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

- A lane that was already on screen when a knob was mapped for the first time may keep the old name until the lane is
  shown again (fold and unfold the track's automation, or reopen the project).
- Bitwig Studio 6.1.7 (Windows x64) only. After a Bitwig update the mod has to be rebuilt against the new version.

## 한국어 요약

- 리모트 컨트롤(장치·프리셋의 매크로 놉) 이름을 바꿔 두면, 그 놉이 가리키는 파라미터의 오토메이션 레인에 그 이름이 보입니다. 예: `CC11` 대신 `Dynamic (CC11)`.
- 놉 이름을 바꾸면 레인 이름도 바로 바뀌고, 놉 이름을 지우면 원래 이름으로 돌아갑니다. 영어·한글 모두 됩니다.
- 여러 겹으로 연결된 경우(프리셋 매크로 → 안쪽 장치 놉) 가장 바깥쪽 이름을 씁니다.
- 화면 표시만 바뀝니다. 오토메이션 데이터와 프로젝트 파일은 건드리지 않으며, mod를 끄면 원래대로 보입니다.
- 놉을 처음 연결할 때 이미 화면에 떠 있던 레인은, 오토메이션을 접었다 펴거나 프로젝트를 다시 열면 새 이름이 보입니다.
- Bitwig Studio 6.1.7(Windows x64) 전용입니다.

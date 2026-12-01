# Track: Double-Click Rename (0.1.8)

Author: dingdongjun. Built against Bitwig Studio 6.1.7, Windows x64. No other mod is needed.

## What it does

Double-click a track header name or a mixer channel name to start the rename, the same as pressing **Ctrl+R** on it.
Type the new name and press **Enter**. Bitwig has this built in ("rename on double-click") but leaves it switched off
for most names; the mod switches it on for these names. Everything else (Ctrl+R, clip double-clicks, creating a clip by
double-clicking an empty part of a track) is Bitwig's own behaviour.

## Changes

- 0.1.8: the clip header double-click is gone. It renamed the track, not the clip, and it took every double-click in the
  top strip of a track lane, also on empty parts: with small tracks a double-click on an empty part of the lane no
  longer created a clip. Bitwig handles those double-clicks again.

## Install

Patchbay > **Add Mod...** > choose `double-click-rename-0.1.8.zip`. Tick **Track: Double-Click Rename**, close Bitwig,
then press **Load**. It only works on Bitwig Studio 6.1.7 (Windows x64).

## 한국어 요약

- 어레인저 트랙 헤더 이름과 믹서 채널 이름을 더블클릭하면 Ctrl+R을 누른 것처럼 이름 바꾸기가 시작됩니다. 새 이름을 입력하고 **Enter**를 누르면 확정됩니다.
- Ctrl+R, 클립 더블클릭, 트랙 빈 곳 더블클릭으로 클립 만들기는 Bitwig 원래 동작 그대로입니다.
- 0.1.8: 클립 헤더 더블클릭 기능을 뺐습니다. 클립이 아니라 트랙 이름을 바꾸는 기능이었고, 트랙 레인 윗부분의 빈 곳 더블클릭까지 가로채서 트랙 높이가 작을 때 빈 곳 더블클릭으로 클립이 생기지 않았습니다.
- 설치: Patchbay에서 **Add Mod...** 로 `double-click-rename-0.1.8.zip`을 추가하고 체크한 뒤, Bitwig를 닫은 상태에서 **Load**. Bitwig Studio 6.1.7(Windows x64) 전용입니다.

## Notes

Experimental. It patches Bitwig's own classes and is tied to Bitwig 6.1.7; after a Bitwig update it has to be
rebuilt against the new version.

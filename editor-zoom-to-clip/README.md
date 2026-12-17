# Editor: Zoom to Clip (0.5.11)

Author: dingdongjun. Built against Bitwig Studio 6.1.7 (Windows x64), Patchbay BML 0.36.0-dev.17. No other mod is needed.

Click an arranger clip (MIDI or audio), on its **header** or anywhere in its **body**. The note or audio editor then
zooms so that exactly that clip, from its start to its end, fills the editor. Neighbouring clips are out of view.
Short clips are zoomed in, long clips zoomed out. If you zoom by hand afterwards, your zoom stays until you click
another clip.

Made for an editor in its own window (for example on a second screen) in **track mode**.

> **Important: set the editor to track mode, not clip mode.** In clip mode the editor shows a single clip instead
> of the whole track, and clicking clips in the arranger does not zoom it. If nothing happens when you click a clip,
> check the editor's mode first.

Known limits:
- During playback with the editor's Follow Playback on, Bitwig keeps scrolling the editor to the playhead, so the
  clicked clip is not shown. Turn Follow Playback off (or stop playback) to see it.
- Only clicks in the arranger zoom the editor. Clicks and drags inside the editor (notes, or the clip bar along the
  editor's top, for example dragging a clip's end to make it longer) never do. (0.5.7: before, dragging the clip's
  end in the editor's clip bar zoomed the editor during the drag and the clip collapsed.)
- 0.5.11: the editor's automation view ("Show automation editor") follows the zoom too. Editor areas Bitwig makes
  again a moment after the click (opening the automation area, a new audio editor) also get the clicked clip's zoom,
  unless you have clicked inside the editor since.
- Tested on Windows with Bitwig Studio 6.1.7 only.

## 한국어 요약

어레인저에서 클립의 **헤더** 또는 **몸통 아무 곳**을 클릭하면(미디·오디오 모두), 에디터가 그 클립의 처음부터
끝까지만 꽉 차게 확대·축소됩니다. 양옆 클립은 보이지 않습니다. 손으로 확대한 상태는 다른 클립을 클릭할 때까지
그대로 유지됩니다. 트랙 모드, 별도 창(듀얼 모니터) 에디터용입니다.

> **주의: 에디터를 클립 모드가 아니라 트랙 모드로 두세요.** 클립 모드에서는 에디터가 트랙 전체가 아니라 클립 하나만
> 보여 주기 때문에, 어레인저에서 클립을 클릭해도 줌이 되지 않습니다. 클릭해도 아무 변화가 없으면 먼저 에디터 모드를
> 확인하세요.
재생 중에 에디터의 "재생 따라가기(Follow Playback)"가 켜져 있으면 Bitwig가 에디터를 플레이헤드로 계속 옮기므로
클릭한 클립이 보이지 않습니다. 따라가기를 끄거나 재생을 멈추면 보입니다.
줌은 어레인저에서 클릭할 때만 합니다. 에디터 안에서 노트나 위쪽 클립 줄을 누르고 끄는 동작(예: 클립 끝을 끌어 늘리기)에는
줌하지 않습니다. (0.5.7: 전에는 에디터 위쪽 클립 줄에서 클립 끝을 끌면 끄는 도중 줌이 바뀌어 클립이 쪼그라들었습니다.)
0.5.11: 에디터의 오토메이션 화면("오토메이션 편집기 표시")도 같이 확대됩니다. 클릭하고 조금 뒤에

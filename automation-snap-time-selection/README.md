# Automation: Snap Time Selection

Drag a rectangle over an automation lane with the pointer tool (an empty spot, no automation points inside): Bitwig
makes a time selection from the rectangle. Bitwig's own snapping is magnetic, so the edges either stick to the
nearest grid line (which can make the selection smaller than the drag, even empty) or stay where they are. With this
mod the time selection is widened to the grid instead: every grid cell the rectangle touches is included.

- The start moves left to the grid line at or before it; the end moves right to the grid line at or after it.
- An edge less than 2 pixels inside a grid line counts as on that line (no extra cell for a near miss).
- Only grid lines count (triplet grids too), not other snap targets such as automation points or clip edges.
- Uses Bitwig's own grid, so it follows the zoom level and the grid settings.
- Hold **Shift** while dragging (Bitwig's own "no snapping" key) to keep the exact range. With snapping switched off
  in Bitwig, the range is kept as well.
- When automation points are inside the rectangle, Bitwig selects those points as usual; nothing changes there.

## 한국어
일반 커서(포인터 도구)로 오토메이션 레인의 빈 곳을 드래그해서 시간 선택을 만들면, 드래그가 걸친 그리드 칸이 모두
들어가도록 선택 범위가 그리드에 맞춰 바깥쪽으로 넓어집니다.

- 시작은 왼쪽 그리드 선으로, 끝은 오른쪽 그리드 선으로 맞춰집니다.
- 선에서 2픽셀 안쪽으로 살짝 모자란 경우는 그 선에서 시작/끝난 것으로 봅니다.
- 그리드 선에만 맞춥니다(셋잇단 그리드 포함). 오토메이션 점이나 클립 경계에는 붙지 않습니다.
- 줌에 따라 바뀌는 비트윅의 현재 그리드를 그대로 씁니다.
- Shift를 누른 채 드래그하면 그리드 없이 드래그한 그대로 선택됩니다.
- 사각형 안에 오토메이션 점이 있으면 원래대로 점이 선택됩니다.

Bitwig Studio 6.1.7, Patchbay BML 0.36.0-dev.17.

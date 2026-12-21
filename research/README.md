# Daily research · 일별 연구 기록

<!-- plum:date 2026-12-21 -->
### 2026-12-21 · markedjs/marked

I proposed a simpler way to split Markdown table rows when every pipe is a separator. On Node 24, median parsing time for an emoji reference with 100 tables fell from 12.97 to 10.91 ms. Prose without tables took about 3% longer.

한 행의 세로줄이 모두 칸 구분자라면 그 행을 바로 나누도록 제안했습니다. Node 24에서 표 100개가 든 이모지 문서의 파싱 시간 중앙값은 12.97ms에서 10.91ms로 줄었습니다. 표 없는 글은 약 3% 느렸습니다.

[PR #4482](https://github.com/markedjs/marked/pull/4482) · [Measurements · 측정 자료](https://github.com/plumspace/marked/tree/b71f557f7b07967077308bc2a2043f80cdd5b409/benchmarks/table-splitting)

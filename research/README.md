# Daily research · 일별 연구 기록

<!-- plum:date 2027-01-02 -->
### 2027-01-02 · mikedh/trimesh

Seven slices of cycloidal.ply took 80.10 ms instead of 83.74 ms when each contour's closing edge was checked with its other edges. Including all 362 closed polygons, time fell from 132.06 to 128.60 ms (medians of 32 pairs on Windows). One long open chain barely changed. OpenAI Codex wrote and tested the patch.

각 윤곽선의 마지막 점과 첫 점이 이어지는지 다른 선분과 함께 확인했습니다. Windows에서 32쌍을 비교한 결과, cycloidal.ply의 단면 7개를 만드는 시간은 중앙값 83.74ms에서 80.10ms로 줄었습니다. 닫힌 다각형 362개까지 추출하면 132.06ms에서 128.60ms로 줄었고, 긴 열린 경로 하나에서는 차이가 거의 없었습니다. OpenAI Codex가 구현하고 검증했습니다.

[PR #2845](https://github.com/mikedh/trimesh/pull/2845) · [Measurements · 측정 자료](https://github.com/plumspace/trimesh/tree/913b059b2ac5fa4610e8a623f98010ec2abeda3d/benchmarks/contour-closure)

<!-- plum:date 2027-01-01 -->
### 2027-01-01 · python-pillow/Pillow

Measuring and drawing four labels at different sizes on a 320×240 image took 1.189 ms, down from 1.357 ms including copy and pixel export (medians of 32 pairs, CPython 3.11.9). Caching the decoded font retained about 13 KB. The first load and a preloaded font showed no clear gain. OpenAI Codex wrote and tested the change.

320×240 이미지에 크기가 다른 라벨 네 개를 그리는 시간이 1.357ms에서 1.189ms로 줄었습니다. 이미지 복사와 글자 크기 측정, 픽셀 출력을 포함해 CPython 3.11.9에서 32쌍을 비교한 중앙값입니다. 글꼴 데이터를 재사용하면서 약 13KB가 메모리에 남습니다. 처음 불러올 때나 글꼴을 미리 준비한 경우에는 뚜렷한 이득이 없었습니다. OpenAI Codex가 구현하고 검증했습니다.

[PR #11210](https://github.com/python-pillow/Pillow/pull/11210) · [Measurements · 측정 자료](https://github.com/plumspace/Pillow/tree/70b22b8e5b15f38857f50ca5e867fefe4a06f755/benchmarks/default-font-loading)

<!-- plum:date 2026-12-31 -->
### 2026-12-31 · fonttools/fonttools

Opening Noto Sans SignWriting, reading glyph order, editing the underline and saving in memory went from 457 to 131 ms (medians of 20 alternating pairs, CPython 3.11.9). It stores 38,001 extra glyph names. Noto Sans KR stores none in post and took 0.5% longer. OpenAI Codex wrote and tested the patch.

Noto Sans SignWriting을 메모리에서 열어 글리프 순서를 읽고 밑줄 위치를 바꿔 저장하는 시간이 457ms에서 131ms로 줄었습니다. CPython 3.11.9에서 원본과 수정본을 번갈아 20회씩 측정한 중앙값입니다. 이 글꼴에는 추가 이름이 38,001개 있습니다. post 표에 이름을 저장하지 않는 Noto Sans KR은 0.5% 더 걸렸습니다. OpenAI Codex가 구현하고 검증했습니다.

[PR #4625](https://github.com/fonttools/fonttools/pull/4625) · [Measurements · 측정 자료](https://github.com/plumspace/fonttools/tree/aeef842f483d1c8a0dd4b96e05b99799a03a56d7/benchmarks/post-name-encoding)

<!-- plum:date 2026-12-30 -->
### 2026-12-30 · pyparsing/pyparsing

Recording source positions for 8,907 tokens took 42.27 ms instead of 134.05 ms on CPython 3.11.9 (medians of 20 paired runs). Reusing the previous position helped in one document. Checking the same offset across 65 documents twice took 63 µs instead of 50 µs. OpenAI Codex wrote and tested the patch.

토큰 8,907개에 원문 위치를 붙일 때 직전 위치를 활용하니 CPython 3.11.9에서 처리 시간이 134.05ms에서 42.27ms로 줄었습니다. 원본과 수정본을 20회씩 번갈아 측정한 중앙값입니다. 문서 65개의 같은 위치를 두 번씩 조회할 때는 50µs에서 63µs로 늘었습니다. 구현과 검증은 OpenAI Codex가 맡았습니다.

[PR #839](https://github.com/pyparsing/pyparsing/pull/839) · [Measurements · 측정 자료](https://github.com/plumspace/pyparsing/tree/26834d05e02b1b78839f2794c0b3774cf66f0068/benchmarks/line-number-lookups)

<!-- plum:date 2026-12-29 -->
### 2026-12-29 · Turfjs/turf

On Node 24, testing 66 polygon pairs took a median of 67.16 ms, down from 127.01 ms across 20 alternating runs per build. A gap ruled out 58 pairs early. In a separate test, filtering 276 tiles that all intersected the selection took 11% longer. OpenAI Codex wrote and tested the patch.

Node 24에서 다각형 66쌍의 교차 여부를 원본과 수정본으로 번갈아 20회씩 검사했습니다. 좌표 범위가 떨어진 58쌍을 일찍 걸러내면서 중앙값이 127.01ms에서 67.16ms로 줄었습니다. 반면 선택 영역과 겹치는 타일 276개만 따로 검사하면 11% 더 걸렸습니다. 구현과 검증은 OpenAI Codex가 맡았습니다.

[PR #3266](https://github.com/Turfjs/turf/pull/3266) · [Measurements · 측정 자료](https://github.com/plumspace/turf/tree/e8edeb8af8e34d50d8c60456be19cd528e61cb90/benchmarks/separated-polygon-pairs)

<!-- plum:date 2026-12-28 -->
### 2026-12-28 · Leaflet/Leaflet

Reusing checkboxes kept keyboard focus when another overlay changed. With the list open, showing and clearing 52 GeoJSON layers took a median of 1.85 ms, down from 20.825 ms in 16 paired Chromium trials including layout. The collapsed case showed no clear gain. OpenAI Codex wrote and tested the patch.

다른 레이어를 켜도 스페이스바로 원래 체크박스를 선택할 수 있도록 키보드 포커스를 유지했습니다. Chromium에서 목록을 열고 GeoJSON 레이어 52개를 모두 켰다가 끄는 작업을 원본과 수정본에서 번갈아 16회씩 측정했습니다. 화면 배치 계산을 포함한 중앙값은 20.825ms에서 1.85ms로 줄었습니다. 목록을 접으면 차이가 뚜렷하지 않았습니다. 수정과 검증은 OpenAI Codex가 수행했습니다.

[PR #10814](https://github.com/Leaflet/Leaflet/pull/10814) · [Measurements · 측정 자료](https://github.com/plumspace/Leaflet/tree/2a5d62d8fb1853d0de5f545e448b5d301287c47d/benchmarks/visible-overlay-toggles)

<!-- plum:date 2026-12-27 -->
### 2026-12-27 · mozman/ezdxf

Streaming vertices into the path builder cut median contour extraction on 59 polylines in usa.dxf from 14.16 to 9.35 ms. Including the file read, the gain was 12%. The map has no arcs. A separate test with 24 arcs changed little. Codex helped with the patch and measurements.

지도 파일 usa.dxf의 경계선 59개를 처리할 때 꼭짓점을 목록에 담지 않고 하나씩 넘겼습니다. 윤곽선 추출 시간의 중앙값은 14.16ms에서 9.35ms로 줄었고, 파일 읽기까지 포함하면 약 12% 단축됐습니다. 이 지도에는 직선만 있습니다. 원호 24개로 따로 측정하니 차이가 작았습니다. 코드 수정과 측정에 Codex를 활용했습니다.

[PR #1603](https://github.com/mozman/ezdxf/pull/1603) · [Measurements · 측정 자료](https://github.com/plumspace/ezdxf/tree/1d5f8f59dcbd2d2b60c5a7f383fbf50e2e6e6b90/benchmarks/lwpolyline-paths)

<!-- plum:date 2026-12-26 -->
### 2026-12-26 · mozman/ezdxf

Following a maintainer’s suggestion, I changed ezdxf to read the vertex format once per batch of points. Rebuilding 59 map polylines with 5,650 vertices took a median of 4.45 ms, down from 7.93 ms. Empty input took 2.0% longer.

관리자의 제안에 따라 ezdxf에서 꼭짓점을 한 묶음씩 추가할 때 형식을 한 번만 해석하도록 바꿨습니다. 꼭짓점 5,650개로 이루어진 지도 경계선 59개를 다시 만드는 시간의 중앙값이 7.93ms에서 4.45ms로 줄었습니다. 빈 입력은 2.0% 더 걸렸습니다.

[PR #1584](https://github.com/mozman/ezdxf/pull/1584) · [Measurements · 측정 자료](https://github.com/plumspace/ezdxf/tree/5f4e37fca088b275d69482efbc4b23c6262e1027/benchmarks/lwpolyline-format)

<!-- plum:date 2026-12-24 -->
### 2026-12-24 · mozman/ezdxf

I changed ezdxf to add vertices in batches. Converting 193 map rings with 5,667 vertices to DXF polylines took a median of 9.94 ms, down from 31.16 ms. Peak traced memory rose by 5 KB. A single point took 3.5% longer.

ezdxf에서 꼭짓점을 한꺼번에 추가하도록 바꿨습니다. 꼭짓점 5,667개로 이루어진 지도 경계선 193개를 DXF 폴리선으로 변환하는 데 걸린 시간의 중앙값은 31.16ms에서 9.94ms로 줄었습니다. 최대 메모리 사용량은 측정 기준으로 5KB 늘었고, 점 하나를 넣을 때는 3.5% 더 걸렸습니다.

[PR #1552](https://github.com/mozman/ezdxf/pull/1552) · [Measurements · 측정 자료](https://github.com/plumspace/ezdxf/tree/7fd76a04876e1240c15a9ff860216600dbe40d9f/benchmarks/lwpolyline-points)

<!-- plum:date 2026-12-23 -->
### 2026-12-23 · Turfjs/turf

I changed how Turf queues nearby points for DBSCAN. With a 1 km radius, median time to group 1,142 bus route vertices fell from 11.54 to 5.79 ms. For 1,200 isolated points, the two runs took 0.7% and 7.1% longer.

Turf의 DBSCAN에서 같은 점을 대기열에 한 번만 넣도록 바꿨습니다. 버스 노선 좌표 1,142개를 반경 1km로 묶는 시간 중앙값은 11.54ms에서 5.79ms로 줄었습니다. 서로 떨어진 점 1,200개는 두 차례 실험에서 각각 0.7%, 7.1% 느려졌습니다.

[PR #3242](https://github.com/Turfjs/turf/pull/3242) · [Measurements · 측정 자료](https://github.com/plumspace/turf/tree/c0382c39520dfe041d5210f53535dfc42c9c1d40/benchmarks/dbscan-queue)

<!-- plum:date 2026-12-22 -->
### 2026-12-22 · mikedh/trimesh

I proposed converting the graph once per cross section so separate contours can reuse it. On a cycloidal assembly, the median time to compute seven sections fell from 85.56 to 59.93 ms. A single cut through a simple block was 0.9% slower.

3D 모델의 한 단면에 여러 윤곽선이 있을 때 그래프를 한 번만 변환하도록 제안했습니다. 사이클로이드 조립 모델의 단면 7개를 만드는 시간 중앙값은 85.56ms에서 59.93ms로 줄었습니다. 단순한 블록을 한 번 자르는 데는 0.9% 더 걸렸습니다.

[PR #2780](https://github.com/mikedh/trimesh/pull/2780) · [Measurements · 측정 자료](https://github.com/plumspace/trimesh/tree/54d8eb67dee8dd1328988823d2c358b7b2c69203/benchmarks/traversal-csr)

<!-- plum:date 2026-12-21 -->
### 2026-12-21 · markedjs/marked

I proposed a simpler way to split Markdown table rows when every pipe is a separator. On Node 24, median parsing time for an emoji reference with 100 tables fell from 12.97 to 10.91 ms. Prose without tables took about 3% longer.

한 행의 세로줄이 모두 칸 구분자라면 그 행을 바로 나누도록 제안했습니다. Node 24에서 표 100개가 든 이모지 문서의 파싱 시간 중앙값은 12.97ms에서 10.91ms로 줄었습니다. 표 없는 글은 약 3% 느렸습니다.

[PR #4482](https://github.com/markedjs/marked/pull/4482) · [Measurements · 측정 자료](https://github.com/plumspace/marked/tree/b71f557f7b07967077308bc2a2043f80cdd5b409/benchmarks/table-splitting)

<!-- plum:date 2026-12-20 -->
### 2026-12-20 · fonttools/fonttools

I changed how FontTools looks up glyphs in VARC fonts. On CPython 3.14, a full pass over advance widths was 10.8–11.1× faster across four Noto CJK test fonts. For just two glyphs, building the index cost more than it saved.

FontTools에서 VARC 글리프를 찾은 위치를 재사용하도록 바꿨습니다. CPython 3.14에서 Noto CJK 테스트 글꼴 4종의 전체 글자 폭을 읽는 속도가 10.8~11.1배 빨라졌습니다. 두 글자만 읽을 때는 색인을 만드는 비용이 더 컸습니다.

[PR #4574](https://github.com/fonttools/fonttools/pull/4574) · [Measurements · 측정 자료](https://github.com/plumspace/fonttools/tree/c8f5ce3056cd73012610aec79f4964a8e2c82392/Benchmarks/varc)

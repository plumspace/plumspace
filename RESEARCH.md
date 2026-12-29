# Plum research · 플럼 연구 노트

I take a question from an open-source project, measure it, and share the code and the cases that got slower.

오픈소스에서 매일 한 가지 질문을 골라 직접 실험합니다. 바꾼 코드와 더 느려진 조건도 함께 공개합니다.

[Research notebook](https://plumspace.github.io/) · [한국어 연구 노트](https://plumspace.github.io/ko/) · [All experiments · 전체 기록](research/README.md)

<details>
<summary>Tools and contributions · 만든 도구와 오픈소스 기여</summary>

| Project | What it does · 쓰임새 |
| --- | --- |
| [Plum Office](https://github.com/plumspace/plum-office) | Assign work to AI teams and compare drafts side by side.<br>AI 팀에 일을 나누고 두 결과를 나란히 비교합니다. [소개](https://plumspace.github.io/plum-office/) · [Releases](https://github.com/plumspace/plum-office/releases) |
| [Plum Steps](https://plumspace.github.io/plum-steps/) | Turn a screen recording into a clickable, editable HTML guide.<br>화면 녹화를 클릭하며 따라 하는 가이드로 만듭니다. [사용 예제](https://plumspace.github.io/ko/guide.html) · [Source](https://github.com/plumspace/plum-steps) |
| [Plum Bench](https://plumspace.github.io/compare/) | Compare timings locally and export an SVG chart or Markdown table.<br>측정값으로 PR에 넣을 표와 그래프를 만듭니다. [한국어](https://plumspace.github.io/ko/compare/) · [Offline](https://plumspace.github.io/compare/plum-bench.html) |
| [zipstage-check](https://github.com/plumspace/zipstage-check) | Compare a release ZIP with its staging folder in CI or on your machine.<br>배포 ZIP에 빠지거나 잘못 들어간 파일을 확인합니다. [사용법](https://github.com/plumspace/zipstage-check/blob/main/README.ko.md) · [Benchmarks](https://github.com/plumspace/zipstage-check/tree/main/benchmarks) |

## Merged upstream · 병합된 기여

| Pull request | Workload · 측정 조건 | Measured result · 측정 결과 |
| --- | --- | ---: |
| [FontTools #4574](https://github.com/fonttools/fonttools/pull/4574) | All widths in four Noto CJK fonts · 글꼴 네 종의 전체 글자 폭 | [10.8–11.1× faster](https://plumspace.github.io/notes/fonttools-varc/) |
| [Marked #4482](https://github.com/markedjs/marked/pull/4482) | Parse an emoji guide · 표 100개가 든 이모지 문서 | [12.97 → 10.91 ms](https://plumspace.github.io/notes/marked-tables/) |
| [ezdxf #1552](https://github.com/mozman/ezdxf/pull/1552) | Convert 193 water rings · 수역 경계 고리 193개 | [31.16 → 9.94 ms](https://plumspace.github.io/notes/ezdxf-batches/) |
| [ezdxf #1584](https://github.com/mozman/ezdxf/pull/1584) | Rebuild 59 map polylines · 지도 경계선 59개 | [7.93 → 4.45 ms](https://plumspace.github.io/notes/ezdxf-format/) |

Each result is for the named workload. Follow the numbers for raw samples and trade-offs.

각 수치는 해당 조건에서 측정한 결과입니다. [한국어 노트](https://plumspace.github.io/ko/#notes)에서 입력 조건을 바꿔 원자료를 볼 수 있습니다.

## More benchmarks · 추가 실험

- [Leaflet #10788](https://github.com/Leaflet/Leaflet/pull/10788) · [Pan a fully visible route](https://plumspace.github.io/notes/leaflet-clipping/) · [경로 전체가 보일 때 지도 이동](https://plumspace.github.io/ko/notes/leaflet-clipping/) · Chromium SVG **0.731 → 0.174 ms**
- [pyparsing #819](https://github.com/pyparsing/pyparsing/pull/819) · [Parse 64 quoted lines](https://plumspace.github.io/notes/pyparsing-strings/) · [따옴표로 감싼 문장 64개 읽기](https://plumspace.github.io/ko/notes/pyparsing-strings/) · Python 3.11 **1.363 → 0.581 ms**
- [Pillow #11074](https://github.com/python-pillow/Pillow/pull/11074) · [Save the first GIF frame](https://plumspace.github.io/notes/pillow-palette/) · [색상표를 줄여 GIF 첫 장 저장](https://plumspace.github.io/ko/notes/pillow-palette/) · **0.358 → 0.280 ms**

</details>

## Research notes · 연구 기록

<!-- plum:daily -->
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

[Daily archive · 일별 기록](research/README.md)

<!-- /plum:daily -->

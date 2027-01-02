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

[Daily archive · 일별 기록](research/README.md)

<!-- /plum:daily -->

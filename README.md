<img src="./assets/one-question-a-day.svg" width="100%" alt="Plum — One question a day">

I take a question from an open-source project, measure it, and share the code and the cases that got slower.

오픈소스에서 매일 한 가지 질문을 골라 직접 실험합니다. 바꾼 코드와 더 느려진 조건도 함께 공개합니다.

[Research notebook](https://plumspace.github.io/) · [한국어 연구 노트](https://plumspace.github.io/ko/) · [GitHub](https://github.com/plumspace?tab=repositories)

## Tools · 직접 만든 도구

| Project | What it does · 쓰임새 |
| --- | --- |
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

## Research notes · 연구 기록

<!-- plum:daily -->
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

[Daily archive · 일별 기록](research/README.md)

<!-- /plum:daily -->

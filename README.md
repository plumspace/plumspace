<img src="./assets/one-question-a-day.svg" width="100%" alt="Plum — One question a day">

## [Plum Steps](https://github.com/plumspace/plum-steps)

Turn a screen recording into a clickable guide. Share one HTML file and drop it back into the editor to make changes. Your media stays on your device.

화면 녹화로 클릭하며 따라 할 수 있는 가이드를 만듭니다. 영상을 서버에 올리지 않고, HTML 파일 하나로 공유하고 다시 편집할 수 있습니다.

[Open editor · 편집기](https://plumspace.github.io/plum-steps/) · [한국어 사용법](https://plumspace.github.io/plum-steps/guide-ko.html) · [Offline download · 오프라인 다운로드](https://github.com/plumspace/plum-steps/releases/latest)

## Research notes · 연구 기록

<!-- plum:daily -->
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

[Daily archive · 일별 기록](research/README.md)

<!-- /plum:daily -->

### [zipstage-check](https://github.com/plumspace/zipstage-check)

I built a Python CLI and GitHub Action to catch missing, extra or changed files in a release ZIP. On five Python wheels, I cut the median time to find duplicate files from **109.12 ms to 38.38 ms**.

배포용 ZIP에 빠지거나 잘못 들어간 파일을 찾는 파이썬 도구입니다. 중복 파일을 찾을 때는 크기와 CRC로 후보를 좁힌 뒤 실제 내용을 비교합니다.

[Release · 설치](https://github.com/plumspace/zipstage-check/releases/tag/v0.1.0)　 [한국어 안내](https://github.com/plumspace/zipstage-check/blob/main/README.ko.md)　 [Benchmarks · 성능 실험](https://github.com/plumspace/zipstage-check/tree/main/benchmarks)

### [FontTools · VARC](https://github.com/fonttools/fonttools/pull/4574)

I proposed reusing glyph positions and copying only the data that changes during drawing. On four Noto CJK test fonts, reading every glyph width was **10.8–11.1× faster** with CPython 3.14.

글자를 찾을 때마다 목록을 훑는 대신 이미 찾은 위치를 재사용하도록 제안했습니다. 두 글자만 읽을 때는 색인 생성 비용이 더 들기 때문에, 짧은 작업과 전체 글꼴을 처리하는 작업을 따로 측정했습니다.

[Pull request #4574 · 변경 제안](https://github.com/fonttools/fonttools/pull/4574)　 [Code & measurements · 재현 방법과 원자료](https://github.com/plumspace/fonttools/tree/c8f5ce3056cd73012610aec79f4964a8e2c82392/Benchmarks/varc)

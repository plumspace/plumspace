<img src="./assets/one-question-a-day.svg" width="100%" alt="Plum — One question a day">

## Research notes · 연구 기록

<!-- plum:daily -->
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

<img src="./assets/one-question-a-day.svg" width="100%" alt="Plum — One question a day">

## Research notes · 연구 기록

### [zipstage-check](https://github.com/plumspace/zipstage-check)

I built a Python CLI and GitHub Action to catch missing, extra or changed files in a release ZIP. On five Python wheels, I cut the median time to find duplicate files from **109.12 ms to 38.38 ms**.

배포용 ZIP에 빠지거나 잘못 들어간 파일을 찾는 파이썬 도구입니다. 중복 파일을 찾을 때는 크기와 CRC로 후보를 좁힌 뒤 실제 내용을 비교합니다.

[Release · 설치](https://github.com/plumspace/zipstage-check/releases/tag/v0.1.0)　 [한국어 안내](https://github.com/plumspace/zipstage-check/blob/main/README.ko.md)　 [Benchmarks · 성능 실험](https://github.com/plumspace/zipstage-check/tree/main/benchmarks)

### [FontTools · VARC](https://github.com/fonttools/fonttools/pull/4574)

I proposed reusing glyph positions and copying only the data that changes during drawing. On four Noto CJK test fonts, reading every glyph width was **10.8–11.1× faster** with CPython 3.14.

글자를 찾을 때마다 목록을 훑는 대신 이미 찾은 위치를 재사용하도록 제안했습니다. 두 글자만 읽을 때는 색인 생성 비용이 더 들기 때문에, 짧은 작업과 전체 글꼴을 처리하는 작업을 따로 측정했습니다.

[Pull request #4574 · 변경 제안](https://github.com/fonttools/fonttools/pull/4574)　 [Code & measurements · 재현 방법과 원자료](https://github.com/plumspace/fonttools/tree/c8f5ce3056cd73012610aec79f4964a8e2c82392/Benchmarks/varc)

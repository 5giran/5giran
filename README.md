# 오기란 Giran Oh · 백엔드 개발자

느린 곳과 깨지는 곳을 재현하고, 측정한 뒤에 고칩니다.
API와 데이터베이스를 중심으로, 화면부터 배포까지 직접 만듭니다.

[ohgiran@gmail.com](mailto:ohgiran@gmail.com) · [Simply Slides 써보기](https://slides.5giran.com)

## 대표 프로젝트

### [Simply Slides](https://github.com/5giran/simply-slides)

휴대폰으로 빠르게 만드는 발표자료 서비스. 기획부터 운영까지 혼자 만들었고, 메모리 4GB 서버 한 대에서 운영합니다.

- 큰 이미지 동시 처리: 픽셀 수 사전 검사와 동시 실행 제한으로 `OutOfMemoryError` 19~20건 → 0건
- 슬라이드 100장 덱의 공유 조회: 쿼리 112개 → 3개

`Java` `Spring Boot` `MySQL` `Redis` `Docker`

[성능 측정](https://github.com/5giran/simply-slides/blob/main/docs/performance.md) · [기술 결정](https://github.com/5giran/simply-slides/tree/main/docs/decisions)

### [loop-ad Decision API](https://github.com/5giran/loop-ad_decision)

숙박 프로모션의 고객 배정과 성과 평가를 처리하는 API. 5인 팀 프로젝트이며, 종료 후 혼자 개선을 이어 갔습니다.

- 사용자 100만 명 배정 배치: 병목 쿼리를 찾아 다시 써서 3.86시간 → 132초
- 가상 사용자 200명 부하: 연결 풀과 대여 시점을 바꿔 오류율 27.13% → 0%

`Python` `FastAPI` `PostgreSQL` `ClickHouse`

[문제 해결 사례](https://github.com/5giran/loop-ad_decision#readme)

### [Pintos](https://github.com/5giran/pintos)

x86-64 교육용 운영체제 팀 프로젝트. 시스템 콜, 보조 페이지 테이블(SPT), 지연 로딩의 구현과 디버깅을 주로 맡았습니다.

`C` `GDB` `QEMU`

## 기술

| 분야 | 사용 기술 |
|---|---|
| 백엔드 | Java, Spring Boot, Python, FastAPI |
| 데이터 | MySQL, PostgreSQL, Redis |
| 인프라 | Docker, Nginx, GitHub Actions |

<sub>성능 수치의 측정 조건은 각 저장소에 있습니다. loop-ad 수치는 로컬 환경에서 측정했습니다.</sub>

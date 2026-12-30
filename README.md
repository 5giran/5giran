<p><img src="assets/banner.svg" width="100%" alt="백엔드 개발자 오기란 Giran Oh"></p>

안녕하세요, 백엔드 개발자 오기란입니다.

다양한 스택으로 서버를 구축하고, 요즘은 화면부터 배포까지 혼자 만든 발표자료 서비스 [Simply Slides](https://slides.5giran.com)를 운영하고 있습니다.<br>
크래프톤 정글에서 운영체제, 메모리 할당기, 웹 프록시를 직접 구현하며 공부했습니다.

<a href="mailto:ohgiran@gmail.com"><img src="assets/badges/email.svg" alt="이메일 ohgiran@gmail.com"></a>

## 대표 프로젝트

### [Simply Slides](https://github.com/5giran/simply-slides)

휴대폰으로 빠르게 만드는 발표자료 서비스.

<p>
  <img src="assets/slides-memo-draft.png" width="28%" alt="메모로 만든 초안 화면">
  <img src="assets/slides-edit.png" width="28%" alt="슬라이드 편집 화면. 문장에서 '메시지'만 강조했다">
  <img src="assets/slides-overview.png" width="28%" alt="슬라이드 전체보기 화면">
</p>

- 대용량 이미지 동시 처리: 동시 실행 제한에 장당 디코딩 메모리 제한(64MB)을 더해 `OutOfMemoryError` 19~20건 → 0건
- 슬라이드 100장 덱의 공유 조회: 쿼리 112개 → 3개

`Java` `Spring Boot` `MySQL` `Redis` `Docker`

[성능 측정](https://github.com/5giran/simply-slides/blob/main/docs/performance.md)과 [기술 결정](https://github.com/5giran/simply-slides/tree/main/docs/decisions)

### [loop-ad Decision API](https://github.com/5giran/loop-ad_decision)

숙박 프로모션의 고객 배정과 성과 평가를 처리하는 API. 5인 팀 프로젝트이며, 프로젝트 종료 후에도 개선을 이어 갔습니다.

- 사용자 100만 명 배정 배치: 병목 쿼리를 찾아 다시 써서 3시간 52분 → 2분 12초
- 가상 사용자 200명 부하: 연결 풀과 대여 시점을 바꿔 오류율 27.13% → 0%

`Python` `FastAPI` `PostgreSQL` `ClickHouse`

[문제 해결 사례](https://github.com/5giran/loop-ad_decision#readme)

### [Pintos](https://github.com/5giran/pintos)

KAIST Pintos를 바탕으로 운영체제의 핵심 기능을 팀원들과 함께 구현하며 공부한 레포입니다.

- 사용자 프로그램: 인자 전달, 시스템 콜, 프로세스 생성과 종료, 파일 디스크립터
- 가상 메모리: 보조 페이지 테이블(SPT), 지연 로딩, 스택 확장, mmap
- 구현하면서 만난 문제의 원인과 해결 과정

`C` `GDB` `QEMU`

## 기술

| 분야 | 사용 기술 |
|---|---|
| 백엔드 | <img src="assets/badges/java.svg" alt="Java"> <img src="assets/badges/spring-boot.svg" alt="Spring Boot"> <img src="assets/badges/python.svg" alt="Python"> <img src="assets/badges/fastapi.svg" alt="FastAPI"> |
| 데이터 | <img src="assets/badges/mysql.svg" alt="MySQL"> <img src="assets/badges/postgresql.svg" alt="PostgreSQL"> <img src="assets/badges/redis.svg" alt="Redis"> |
| 인프라 | <img src="assets/badges/aws.svg" alt="AWS"> <img src="assets/badges/docker.svg" alt="Docker"> <img src="assets/badges/nginx.svg" alt="Nginx"> <img src="assets/badges/github-actions.svg" alt="GitHub Actions"> |

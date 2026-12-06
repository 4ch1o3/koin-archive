<div align="center">

<img src="assets/cover.png" width="128" alt="Koin logo">
<h3>Koin</h3>

<p>외국인 관광객·유학생을 위한 한국 생활 올인원 가이드<br/>You can be a <strong>Ko</strong>rea <strong>In</strong>sider.</p>

<p>
  <a href="https://apps.apple.com/us/app/koin/id6760605411"><img src="assets/download_app_store.svg" alt="Download on the App Store" height="40"></a>
  &nbsp;
  <a href="https://play.google.com/store/apps/details?id=kr.koreainsider.koin"><img src="assets/download_play_store.svg" alt="Get it on Google Play" height="40"></a>
</p>
</div>
<br>

## 서비스 소개

한국에서 필요한 정보를 얻으려면 지도, 번역, 여행 정보, 커뮤니티 서비스를 오가야 하는 **정보의 파편화** 문제가 있고, 번역만으로는 현지인이 공유하는 맥락까지 얻기 어렵습니다.  
Koin은 이 흐름을 하나의 앱으로 모아, 상황에 맞는 진입점을 제공하기 위해 만든 서비스입니다.

- **AI 카메라(Kamera)**  
  눈앞의 문제를 바로 해결: 음식, 사물, 장소·표지판을 촬영하고 질문을 고르면 AI가 맥락까지 설명

- **큐레이션(Kuration) · 커뮤니티(Kommunity)**  
  현지 맥락 탐색: 한국 생활·여행 정보를 정리한 콘텐츠와, 사용자끼리 경험을 묻고 나누는 게시판(댓글, 팔로우, 알림)

- **지도(K-Map)**  
  현지인이 찾는 장소 발견: Naver Map 기반으로 로컬 매장과 스팟을 소개하고, 리뷰와 제휴 매장 쿠폰 제공

- **다국어**  
  17개 언어 지원

<br>

> [!NOTE]  
> 소스코드는 비공개 저장소에 있어 공개할 수 없습니다. 이 문서는 개발과 비개발에 걸쳐 제가 기여한 내용을 문제 배경, 판단 근거, 결과와 남은 한계까지 정리한 문서입니다. 코드 블록은 구조를 설명하는 데 필요한 부분만 발췌했고, 서비스 정책, API 상세, 키 값은 제외했습니다.

## 한눈에 보기

| 항목      | 내용                                                                                                                                                                       |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 플랫폼    | iOS / Android (Flutter)                                                                                                                                                    |
| 기간      | 2025.10.12 ~ 2026.12.04 (개발 착수 → 정식 출시 6개월, 이후 운영)                                                                                                           |
| 역할      | 클라이언트 개발(주 담당), 개발 총괄 및 프로젝트 관리, 기획·디자인 협업, 배포·운영                                                                                          |
| 기여 규모 | 클라이언트 저장소 전체 커밋 1,593개 중 1,476개 작성 (92.6%)                                                                                                                |
| 기술 스택 | Flutter, Riverpod 3 (codegen), Freezed 3, Dio, go_router, easy_localization (17개 언어), Firebase (Analytics, Messaging, Remote Config), Amplitude, Naver Map, Xcode Cloud |

### 역할

UI 프로토타입만 있던 단계에 합류해, 개발 착수부터 정식 출시까지 6개월 동안 클라이언트 개발을 주도하고 출시 이후 운영까지 맡았습니다.

- 2025.10.12 합류
- 2026.04.22 Play Store / App Store 정식 출시 (v2.0.0)
- ~ 2026.12.04 운영
- 자세한 일정과 업무 범위: [비개발 기여 — 역할 상세](docs/non-dev.md#1-역할-상세)

### 성과

- 누적 다운로드 11,700회 이상
  - Play Store 6,123회 이상 (2026.11.29 기준)
  - App Store 5,600회 이상 (2026.11.30 기준)

- 2026 학생 창업 유망팀 U300+ 수료
- 모두의창업 1기 일반・기술 트랙 2라운드 진출
- 2026 ST창업박람회 우수상 수상
- 서울과학기술대학교 창업지원단 평가 장학금 (3회)
  - 창업오디션 (2025.12)
  - 창업동아리 평가 (2025, 2026)

---

## 화면 · 핵심 기능

<sub>\*모든 화면은 2026.12.06 기준 스토어에 배포된 v3.6.0 버전입니다.</sub>

<p>
  <img src="assets/screen-home-kuration.png" alt="홈 / 큐레이션" width="425">
  <br><sub>홈 / 큐레이션</sub>
</p>

<p>
  <img src="assets/screen-kamera-flow.png" alt="Kamera 흐름" width="319">
  <br><sub>Kamera 흐름</sub>
</p>

<p>
  <img src="assets/screen-kommunity.png" alt="커뮤니티" width="209">
  <br><sub>커뮤니티</sub>
</p>

<p>
  <img src="assets/screen-kmap.png" alt="지도" width="425">
  <br><sub>지도</sub>
</p>

<p>
  <img src="assets/screen-signup-flow.png" alt="회원가입" width="425">
  <br><sub>회원가입</sub>
</p>

| 기능               | 설명                                    | 주요 구현 포인트                                                                                                                           |
| ------------------ | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Kamera (AI 카메라) | 카테고리 → 촬영/갤러리 → 질문 → AI 답변 | 단계 상태를 notifier 하나에서 관리, 응답 폴링, 일반/빠른 카메라 두 흐름 공유 ([상세](docs/case-studies.md#2-카메라-기능의-상태-책임-분리)) |
| 회원가입           | 이메일/소셜 가입, 10단계                | 단계 목록을 데이터로 정의, 상위 화면이 진행 관리 ([상세](docs/case-studies.md#1-회원가입-fat-widget-리팩토링))                             |
| 인증               | 이메일 로그인, Google/Apple OAuth       | 401 응답 시 토큰 재발급을 한 번만 수행하고 대기 중인 요청은 결과를 공유 ([상세](docs/case-studies.md#4-동시-401-응답의-토큰-재발급-처리))  |
| 앱 진입 제어       | 점검, 강제 업데이트, 딥링크             | go_router의 redirect 한 곳에서 우선순위대로 처리 ([상세](docs/architecture.md#라우팅--단일-redirect-게이트))                               |
| 목록 페이지네이션  | 매장·혜택·팔로잉·리뷰·댓글·게시글 목록  | 페이지 상태 공통화, 중복 요청·늦은 응답 처리, 실패 시 재시도 ([상세](docs/case-studies.md#3-목록-페이지네이션-공통화))                     |
| 다국어             | 17개 언어                               | easy_localization, LLM 번역 가이드 운영 ([상세](docs/non-dev.md#4-데이터-분석--ai-활용))                                                   |

---

## 주요 기여 — 개발

> 상세: [프로젝트 구조 · 상태 관리](docs/architecture.md) · [문제 → 개선 사례](docs/case-studies.md)

**1. 회원가입 Fat Widget 리팩토링** — [상세](docs/case-studies.md#1-회원가입-fat-widget-리팩토링)

- 문제: 각 단계 화면이 폼 상태·검증·API 호출·다음 화면 결정을 모두 직접 처리해, 단계 순서를 바꾸려면 여러 화면을 고쳐야 했음
- 개선: 단계 목록을 데이터로 정의하고, 최상위 화면이 각 단계에 `onNext`/`onBack`만 주입. 공통 레이아웃과 제출 로직(notifier)을 분리
- 결과: 단계 변경이 리스트 수정으로 끝나고, 검증·제출 로직을 단위 테스트로 검증

**2. 카메라 기능의 상태 책임 분리** — [상세](docs/case-studies.md#2-카메라-기능의-상태-책임-분리)

- 문제: 촬영 → 질문 → AI 분석 대기(폴링) → 답변 흐름과 타이머가 화면 생명주기에 묶이고, 일반/빠른 카메라에 같은 로직이 필요
- 개선: 단계 전이·폴링·로그아웃 처리를 notifier 하나에 모으고, 화면은 상태에 따라 그리기만 하도록 분리
- 결과: 두 카메라 흐름이 같은 로직을 공유하고, 탭 이동이나 화면 재생성에도 분석 상태가 유지됨

**3. 목록 페이지네이션 공통화** — [상세](docs/case-studies.md#3-목록-페이지네이션-공통화)

- 문제: 목록마다 페이지 번호·요청 중 여부를 따로 관리해 코드가 반복되고, 조건 변경 시 늦은 응답이 섞이는 문제
- 개선: 페이지 정보를 상태로 옮기고, 이어받기 로직을 mixin 하나로 통일
- 결과: 새 목록은 `fetchPage` 하나만 구현하면 되고, 현재 6개 목록에서 사용

**그 밖에** — [상세](docs/architecture.md)

- provider가 직접 하던 API 호출을 repository로 분리하고 Dio를 주입받는 구조로 전환, HTTP 에러를 도메인 예외로 변환 — [상세](docs/architecture.md#repository-패턴--provider에서-api-호출-분리)
- 동시에 401이 발생할 때 토큰 재발급을 한 번으로 묶는 인터셉터 (남은 한계와 개선 방향 포함) — [상세](docs/case-studies.md#4-동시-401-응답의-토큰-재발급-처리)
- 점검·강제 업데이트·OAuth 딥링크·로그인 확인을 한 곳에서 처리하는 라우터 redirect
- 운영하며 드러난 기술 부채의 원인과 개선 방향 정리 ([회고](docs/case-studies.md#5-회고-남은-기술-부채와-개선-방향))

---

## 주요 기여 — 비개발

> 상세: [비개발 기여](docs/non-dev.md)

- **디자인**: 디자인 시스템 정리, 터치 영역·overflow 등 UI 구현 가이드라인 수립 — [상세](docs/non-dev.md#3-디자인-반영--개선)
- **데이터 · AI**: 카메라 이용 경험 개선을 위한 불만족 수치 조사 및 정성 평가, LLM 번역 가이드로 15개 언어 번역 운영 — [상세](docs/non-dev.md#4-데이터-분석--ai-활용)
- **프로젝트 관리**: Jira 운영 컨벤션 개선, 팀 개발 프로세스 매뉴얼, 인수인계 문서 14종 체계 — [상세](docs/non-dev.md#5-프로젝트-관리)
- **CI/CD**: Xcode Cloud 워크플로 3종 구성(Dev/QA/Release), 환경별 설정 주입 — [상세](docs/non-dev.md#6-cicd--배포)

---

## 문서 구성

| 문서                                         | 내용                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------ |
| [docs/architecture.md](docs/architecture.md) | 폴더 구조, 상태 관리, Repository, 네트워크, 라우팅                       |
| [docs/case-studies.md](docs/case-studies.md) | 문제 → 개선 사례 4개(회원가입, 카메라, 페이지네이션, 토큰 재발급)와 회고 |
| [docs/non-dev.md](docs/non-dev.md)           | 역할 상세, 기획, 디자인, 데이터·AI, 프로젝트 관리, CI/CD                 |

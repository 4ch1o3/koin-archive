# Koin 프로젝트 구조 · 상태 관리

[← README로 돌아가기](../README.md)

## 폴더 구조

Feature-First 구조를 채택했습니다.  
여러 기능이 함께 쓰는 인프라는 `core`, 공용 화면·위젯은 `shared`에 두었습니다.

```
lib/
├── core/                      # 앱 전반 인프라
│   ├── app/                   # 초기화, 분석(analytics), 로케일, 버전 정보
│   ├── common/                # enum 타입, 예외, 확장, 유틸 함수
│   ├── config/                # 빌드 시 주입되는 환경 설정
│   ├── design_systems/        # 테마, 공통 위젯/다이얼로그
│   └── infra/
│       ├── api/               # Dio, 인터셉터, 공통 응답 모델
│       ├── router/            # go_router 설정, redirect
│       └── storage/           # secure storage
├── features/                  # 기능별 폴더 (18개)
│   └── <feature>/
│       ├── model/             # Freezed 데이터 모델
│       ├── repository/        # API 호출 (abstract + Impl)
│       └── presentation/
│           ├── providers/     # Riverpod notifier/provider
│           ├── screens/
│           └── widgets/
└── shared/                    # 여러 기능이 공유하는 repository, 화면, 위젯
```

## 상태 관리 – Riverpod 3 (codegen)

- `@riverpod` / `@Riverpod(keepAlive: true)` 어노테이션과 코드 생성을 사용합니다. 인증, Dio, 탭 컨트롤러처럼 앱 생애주기 동안 살아 있어야 하는 것만 `keepAlive`로 둡니다.
- 데이터 모델은 Freezed로 불변 객체를 만들고, API 응답은 `CommonResponse<T>`로 감쌉니다.
- 화면은 provider를 `watch`해서 그리고, 상태 변경은 notifier 메서드를 통해서만 합니다.

`ProviderScope`에 전역 재시도 정책을 두어, 일시적인 실패는 지수 백오프로 최대 3번 재시도하고 예상된 예외는 재시도하지 않게 했습니다.

```dart
Duration? myRetry(int retryCount, Object error) {
  if (retryCount >= 3) return null;
  if (error is ProviderException) return null;

  return Duration(milliseconds: 200 * (1 << retryCount)); // Exponential backoff
}
```

## Repository 패턴 — provider에서 API 호출 분리

### 배경

초기에는 화면 상태를 담당하는 provider(notifier)의 메서드가 API 호출까지 직접 했습니다. 메서드마다 공용 Dio를 꺼내 쓰고, 로그인 여부를 확인해 조기 반환하고, URL·쿼리를 조립하고, 응답 JSON을 파싱하고, 에러를 각자 방식으로 삼켰습니다.

```dart
// Before: 목록 provider 안의 조회 메서드 (발췌)
Future<List<Kuration>> fetchKurations(KurationTabType boardType, {KurationSortOption? sortBy, int? page}) async {
  final dio = ref.read(dioProvider);
  final authState = ref.read(authProvider).value?.accessToken;
  if (authState == null) return [];

  // URL·쿼리 조립 ...
  try {
    final response = await dio.get(url, queryParameters: queryParameters);
    if (response.data.isEmpty) return [];
    final boardResponse = BoardResponse.fromJson(response.data, /* ... */);
    // 상태 갱신 ...
  } catch (e) {
    // 메서드마다 다른 방식으로 처리
  }
}
```

이 구조의 문제는 아래와 같았습니다.

- **책임 혼재**: 상태 관리 코드 안에 통신·파싱·에러 처리가 섞여, provider가 길어지고 읽기 어려움
- **에러 처리가 제각각**: 어떤 메서드는 빈 목록, 어떤 메서드는 `false`, 어떤 메서드는 예외를 던져 화면에서 실패를 일관되게 처리하기 어려움
- **테스트가 어려움**: API 호출이 provider 안에 박혀 있어, 상태 로직만 따로 검증할 수 없음

### 전환 내용

`refac/repository` 브랜치에서 큐레이션, 카메라, 댓글, 커뮤니티 순서로 API 호출을 repository로 옮겼습니다.

```
abstract class XRepository           ← provider는 이 타입만 앎
class XRepositoryImpl implements ... ← 생성자로 Dio를 주입받아 실제 호출
@riverpod XRepository xRepository()  ← ref.watch(dioProvider)로 주입, 테스트에서 Mock으로 교체
```

```dart
@riverpod
CommentRepository commentRepository(Ref ref) =>
    CommentRepositoryImpl(ref.watch(dioProvider));
```

- **provider**: repository 메서드를 호출하고, 결과로 상태만 갱신합니다.
- **repository**: URL·쿼리 조립, 응답 파싱, 그리고 **HTTP 에러를 의미 있는 예외로 바꿔 올리는 일**을 맡습니다.

예를 들어 AI 분석 repository는 `DioException`을 상태 코드·서버 에러 코드에 따라 `ServerException`, `AnalysisRequestFailAiAnalysisException` 같은 타입이 있는 예외로 바꿔 던집니다. provider는 HTTP 세부 사항을 몰라도 예외 타입만으로 분기할 수 있습니다.

```dart
// Repository: HTTP 에러 → 도메인 예외로 변환 (발췌)
} on DioException catch (e) {
  final statusCode = e.response?.statusCode;
  if (statusCode != null && statusCode >= 500) throw ServerException('서버 에러');
  switch (/* 서버 에러 코드 */) {
    case ...: throw AnalysisRequestFailAiAnalysisException();
    case ...: throw AccessNotAllowedAiAnalysisException();
    default:  throw UnspecifiedAiAnalysisException();
  }
}
```

```dart
// Provider: 예외 타입으로만 분기
try {
  final id = await ref.read(aiAnalysisRepositoryProvider).sendAnalysisRequest(/* ... */);
  // ...
} on AiAnalysisException catch (e) {
  state = state.copyWith(workflow: KameraWorkflow.question, exception: e);
}
```

### 효과

- **책임 분리**: provider는 상태, repository는 통신·파싱·에러 변환으로 역할이 나뉘었습니다.
- **일관된 에러 처리**: 실패가 타입이 있는 예외로 올라오므로 화면은 예외 종류에 맞는 메시지만 고르면 됩니다.
- **테스트 가능**: Dio를 주입받기 때문에 mocktail로 Dio나 Repository를 Mock으로 바꿔 끼워 요청 본문과 상태 전이를 검증할 수 있습니다. (`test/` 아래 30여 개 테스트 파일: 댓글·쿠폰·큐레이션 repository, 회원가입 검증·제출, Kamera 폴링, 페이지네이션 등)
- **인증 처리 일관성**: repository가 Dio를 직접 만들지 않고 공용 Dio를 주입받으므로, 토큰 첨부·재발급 인터셉터가 모든 요청에 똑같이 적용됩니다. ([사례 4](case-studies.md#4-동시-401-응답의-토큰-재발급-처리) 참고)

### 남은 범위

현재 공용 Dio를 쓰는 파일은 repository 30개, provider에서 직접 호출하는 파일 5개(회원가입·계정 관리, 커뮤니티 게시글 상세 등)입니다. 범위가 넓어 일부를 옮기지 못했고, 이 부분은 [회고 ③](case-studies.md#5-회고-남은-기술-부채와-개선-방향)에 개선 방향과 함께 정리했습니다.

## 네트워크

공용 Dio(`dioProvider`)에 인증 인터셉터, 에러 분류 인터셉터, 로그 인터셉터를 순서대로 붙여 사용합니다. 토큰 만료 시 재발급 처리는 [문제 → 개선 사례 4](case-studies.md#4-동시-401-응답의-토큰-재발급-처리)에 정리했습니다.

## 라우팅 – 단일 redirect 게이트

앱 진입 조건이 많아서(서버 점검, 초기화 완료 여부, 강제 업데이트, OAuth 딥링크, 로그인 여부), 화면마다 검사하지 않고 go_router의 `redirect` 한 곳에서 아래 순서대로 판단합니다. 관련 상태(점검/인증/초기화/업데이트)가 바뀌면 라우터가 다시 평가되도록 `Listenable`로 묶었습니다.

```
1. 서버 점검 중          → /maintenance
2. 앱 초기화 미완료      → 대기
3. 강제 업데이트 필요    → 업데이트 안내
4. OAuth 딥링크 파라미터 → 소셜 가입 / 계정 연결 / 로그인 콜백 화면
5. 비공개 페이지 + 미로그인 → 로그인 화면
```

이렇게 해서 "어느 화면에서 앱을 열어도 같은 규칙이 적용된다"는 것이 보장되고, 새 조건을 추가할 때도 한 곳만 수정하면 됩니다.

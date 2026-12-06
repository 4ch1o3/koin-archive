# 문제 → 개선 사례

[← README로 돌아가기](../README.md)

1. [회원가입 Fat Widget 리팩토링](#1-회원가입-fat-widget-리팩토링)
2. [카메라 기능의 상태 책임 분리](#2-카메라-기능의-상태-책임-분리)
3. [목록 페이지네이션 공통화](#3-목록-페이지네이션-공통화)
4. [동시 401 응답의 토큰 재발급 처리](#4-동시-401-응답의-토큰-재발급-처리)
5. [회고: 남은 기술 부채와 개선 방향](#5-회고-남은-기술-부채와-개선-방향)

---

## 1. 회원가입 Fat Widget 리팩토링

회원가입은 약관 동의부터 관심사 선택까지 최대 10단계입니다. 프로젝트를 넘겨받은 뒤 두 번에 걸쳐 구조를 바꿨습니다.

| 단계         | 상태                                                                          | 남은 문제                                             |
| ------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------- |
| 0. 인수 시점 | UI만 있는 프로토타입. 입력값을 생성자 인자로 다음 화면에 넘김                 | 단계가 진행될수록 인자가 늘어나고, 중간에 값이 유실됨 |
| 1. 기능 연결 | 가입 정보를 provider에 모으고 서버 API 연결                                   | 다음 화면 결정·검증·제출이 여전히 각 화면 안에 있음   |
| 2. 리팩토링  | 단계 목록 데이터화, `onNext`/`onBack` 주입, 공통 레이아웃, 제출 notifier 분리 | —                                                     |

### 0단계 — 넘겨받은 프로토타입

각 화면은 `StatefulWidget`과 `setState`로 입력값만 들고 있었고, 다음 화면을 직접 push하면서 지금까지 받은 값을 생성자 인자로 넘겼습니다.

```dart
// 방문 정보 화면 → 관심사 화면: 4개 전달
Navigator.of(context).push(
  MaterialPageRoute(
    builder: (context) => CategorySelectionScreen(
      selectedNationality: _selectedNationality!,
      selectedLanguage: _selectedLanguage!,
      selectedResidenceType: _selectedResidenceType!,
      selectedResidencePeriod: _selectedResidencePeriod!,
    ),
  ),
);

// 관심사 화면 → 개인정보 화면: 7개 전달 (위 4개 + 관심사 3개)
// 개인정보 화면 → 인증 코드 화면: email 1개만 전달 → 앞에서 고른 값이 이후 단계로 이어지지 않음
Navigator.of(context).push(
  MaterialPageRoute(builder: (context) => SecurityCodeScreen(email: email)),
);
```

- 단계를 하나 추가하면 그 뒤 모든 화면의 생성자를 고쳐야 했습니다.
- 실제로 중간 화면에서 값이 빠져, 마지막에 가입 정보를 한 번에 제출할 수 없는 구조였습니다.
- 입력값 검증, 버튼 스타일, 문구(하드코딩), 선택지 목록도 화면마다 따로 있었습니다.

### 1단계 — 기능 연결, 그리고 남은 문제

가입 정보를 `registerProvider` 하나에 모아 단계마다 저장하게 하고, 이메일 인증·중복 확인·가입 제출 API를 연결했습니다. 값 유실 문제는 해결됐지만, 서비스 요구사항이 붙으면서 각 화면이 아래를 **모두 직접** 처리하는 fat widget이 되었습니다.

- 입력 컨트롤러와 `setState`로 관리하는 폼 상태
- 입력값 검증, 중복 확인 같은 API 호출
- 제목·버튼·뒤로가기 같은 공통 레이아웃
- **다음에 어느 화면으로 갈지 결정**

예를 들어 아이디 설정 화면은 가입 방식에 따라 다음 화면을 직접 골라 push했습니다.

```dart
// Before: 아이디 설정 화면이 "다음 단계"를 직접 알고 있음
submitCallback: () {
  ref.read(registerProvider.notifier).setUsername(_usernameController.text);

  widget.isSocialSignUp
      ? Navigator.of(context).push(
          MaterialPageRoute(
            builder: (context) => SignUpInfoScreen(isSocialSignUp: widget.isSocialSignUp),
          ),
        )
      : Navigator.of(context).push(
          MaterialPageRoute(builder: (context) => SetPasswordScreen()),
        );
},
```

이 구조에서는 **단계 순서를 바꾸거나 단계를 하나 추가하려면, 앞뒤 화면의 이동 코드를 모두 찾아 고쳐야** 했습니다. 이메일/소셜 가입의 분기도 여러 화면에 흩어져 있어서, 기획에서 가입 단계가 바뀔 때마다 수정 범위가 커졌습니다. 마지막 화면(관심사 선택)은 가입 제출 API 호출, 소셜 가입 토큰 만료 처리, 결과 다이얼로그까지 담당했고, 이메일 인증 화면은 340줄이 넘었습니다.

### 2단계 — 개선 방향

> 각 단계 화면은 **"내 입력이 끝났다(onNext)"와 "뒤로 가겠다(onBack)"만 알면 된다.**
> 순서와 분기는 최상위 화면 한 곳에서, 공통 UI는 레이아웃 위젯에서 담당한다.

```mermaid
flowchart LR
  subgraph Before
    A1[약관] -->|push| A2[필수정보]
    A2 -->|push| A3[이메일인증]
    A3 -->|"push (분기)"| A4[아이디]
    A4 -->|"isSocial ? push A : push B"| A5[비밀번호]
    A5 -->|push| A6[...]
    A6 -->|"submit + 다이얼로그"| A7[완료]
  end
```

```mermaid
flowchart TB
  subgraph After
    F["SignupFlowScreen<br/>(단계 목록 · 현재 index · 제출 결과 처리)"]
    S["signupStepsFor(method)<br/>이메일/소셜 단계 목록"]
    L["SignupLayout<br/>(제목 · 하단 버튼 · 로딩 · 뒤로가기)"]
    F --> S
    F -->|"onNext / onBack 주입"| T1[약관 Step]
    F -->|"onNext / onBack 주입"| T2[필수정보 Step]
    F -->|"onNext / onBack 주입"| T3[... Step]
    T1 & T2 & T3 --> L
    F -->|submit| N["SignupSubmission notifier<br/>(결과 enum만 반환)"]
  end
```

### 개선 내용

**① 단계 정의를 데이터로 분리**

단계는 enum으로, 가입 방식별 순서는 리스트로 정의했습니다. 단계 순서를 바꾸거나 추가할 때는 이 리스트만 수정하면 됩니다.

```dart
enum SignupStep {
  agreement(title: "signup_step_agreement_title"),
  requiredInfo(title: "signup_step_requiredInfo_title"),
  emailVerification(title: "signup_step_emailVerification_title"),
  createUsername(
    title: "signup_step_createUsername_title",
    subtitle: "signup_step_createUsername_subtitle",
  ),
  createPassword(title: "signup_step_createPassword_title"),
  // ...
  userGoals(title: "signup_step_userGoal_title");

  const SignupStep({required this.title, this.subtitle});
  final String title;     // l10n key
  final String? subtitle; // l10n key
}
```

```dart
enum SignupMethod { email, social }

const List<SignupStep> _emailSignupSteps = [
  SignupStep.agreement,
  SignupStep.requiredInfo,
  SignupStep.emailVerification,
  SignupStep.createUsername,
  SignupStep.createPassword,
  // ...
];

const List<SignupStep> _socialSignupSteps = [
  SignupStep.agreement,
  SignupStep.requiredInfo,
  SignupStep.createUsername, // 소셜 가입은 이메일 인증·비밀번호 단계 없음
  // ...
];

List<SignupStep> signupStepsFor(SignupMethod method) => switch (method) {
  SignupMethod.email => _emailSignupSteps,
  SignupMethod.social => _socialSignupSteps,
};
```

이전에는 여러 화면의 `isSocialSignUp ? ... : ...`로 흩어져 있던 이메일/소셜 분기가 이 리스트 두 개로 정리되었습니다.

**② 최상위 화면이 진행을 관리하고, 단계에는 콜백만 주입**

`SignupFlowScreen`이 현재 index를 들고, 중첩 `Navigator`의 `pages`를 index까지의 단계로 구성합니다. 각 단계 위젯은 `onNext`, `onBack`만 받습니다.

```dart
Widget _buildStep(SignupStep step) {
  final onBack = step == _steps.first ? _exit : null;

  return switch (step) {
    SignupStep.agreement => SignupAgreementStep(onNext: _next, onBack: onBack),
    SignupStep.requiredInfo => SignupRequiredInfoStep(onNext: _next, onBack: onBack),
    // ...
    SignupStep.userGoals => SignupUserGoalsStep(onNext: _submit, onBack: onBack), // 마지막 단계만 제출
  };
}
```

- 단계 위젯은 자신이 몇 번째인지, 다음이 무엇인지 모릅니다. `onNext`가 "다음 단계"일지 "제출"일지도 상위 화면이 정합니다.
- `pages`를 상태로부터 선언적으로 만들기 때문에, 시스템 뒤로가기나 iOS 스와이프로 페이지가 사라져도 `onDidRemovePage`에서 index를 맞춰 상태와 화면이 어긋나지 않습니다.

**③ 공통 레이아웃 분리**

제목, 하단 "다음" 버튼, 로딩 표시, 뒤로가기 처리(`PopScope`), 문의 링크를 `SignupLayout` 하나로 모았습니다. 각 단계는 입력 영역만 작성합니다.

```dart
class SignupInterestTopicStep extends ConsumerWidget {
  const SignupInterestTopicStep({super.key, required this.onNext, required this.onBack});

  final VoidCallback onNext;
  final VoidCallback? onBack;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return SignupLayout(
      titleKey: SignupStep.interestTopic.title,
      showInquiryLink: false,
      onProceedTap: onNext,
      canProceed: true,
      isLoading: false,
      child: const Column(
        spacing: 24,
        children: [
          Expanded(child: SingleChildScrollView(child: _InterestTopicChips())),
          PageIndicator(length: 3, currentIndex: 0),
        ],
      ),
    );
  }
}
```

**④ 제출 로직은 notifier로, 화면은 결과만 처리**

가입 제출(이메일/소셜 분기, 소셜 토큰 만료 처리, 예외 처리)은 `SignupSubmission` notifier가 맡고, 결과는 enum 하나로만 내보냅니다. 화면은 `ref.listen`으로 결과를 받아 다이얼로그만 띄웁니다.

```dart
enum SignupSubmitResult { idle, success, failed, sessionExpired }

@riverpod
class SignupSubmission extends _$SignupSubmission {
  @override
  AsyncValue<SignupSubmitResult> build() => const AsyncData(SignupSubmitResult.idle);

  Future<void> submit(SignupMethod method) async {
    if (state.isLoading) return;          // 중복 제출 방지
    state = const AsyncLoading();
    final result = await _submit(method);
    if (!ref.mounted) return;
    state = AsyncData(result);
  }

  Future<SignupSubmitResult> _submit(SignupMethod method) async {
    // 이메일: register() / 소셜: regToken 확인 후 oAuthRegisterUser()
    // 401 → tokenExpired, 그 외 실패 → failed
    // ...
  }
}
```

**⑤ 테스트 추가**

UI와 로직을 분리한 덕분에 위젯 없이 로직만 테스트할 수 있게 되었고, 같은 작업에서 테스트를 함께 추가했습니다.

- `signup_validation_test` — 각 단계 입력값 검증 규칙
- `signup_submission_provider_test` — 이메일/소셜 제출, 토큰 만료, 실패 시 결과 enum
- `email_verification_provider_test` — 인증 코드 요청/확인 상태 전이
- `signup_keywords_test`, `signup_dropdown_search_test` 등

### 결과

|                     | Before                               | After                                   |
| ------------------- | ------------------------------------ | --------------------------------------- |
| 단계 순서 변경·추가 | 앞뒤 화면의 이동 코드 수정           | 단계 리스트 한 줄 수정 + 단계 위젯 추가 |
| 이메일/소셜 분기    | 여러 화면에 `isSocialSignUp` 조건    | `signupStepsFor()` 한 곳                |
| 공통 UI             | 화면마다 반복                        | `SignupLayout` 하나                     |
| 제출·에러 처리      | 마지막 화면 안에 API·다이얼로그 혼재 | notifier(결과 enum) + 화면(다이얼로그)  |
| 테스트              | 위젯에 묶여 있어 어려움              | 검증·제출 로직 단위 테스트              |

---

## 2. 카메라 기능의 상태 책임 분리

### 문제

Kamera는 **카테고리 선택 → 촬영(또는 갤러리) → 질문 선택 → 분석 대기 → 답변** 순서로 진행됩니다. 여기에 아래 조건이 겹칩니다.

- AI 분석은 요청 후 결과가 나올 때까지 **서버를 주기적으로 조회**해야 합니다. (short polling)
- 홈 화면의 **빠른 카메라**는 같은 기능이지만 단계가 다릅니다(카테고리·질문 선택 없이 바로 분석 요청).
- 분석 중 사용자가 뒤로 가거나, 다시 질문하거나, **로그아웃할 수도** 있습니다.

이 로직이 화면 위젯에 있으면 위젯이 다시 그려지거나 사라질 때 타이머·상태가 함께 꼬이고, 일반/빠른 카메라에 같은 로직이 중복됩니다.

### 개선 내용

> **흐름과 상태의 책임은 notifier 하나가 모두 갖고, 화면은 그 상태를 보고 그리기만 한다.**

```mermaid
flowchart LR
  subgraph Notifier["KameraWorkflowState (keepAlive, family: common / quick)"]
    direction TB
    W["workflow<br/>domain → camera → question → loading → answer"]
    P["폴링 Timer<br/>(responseId 일치 시에만 갱신)"]
    A["authProvider listen<br/>로그아웃 시 폴링 중단·초기화"]
  end
  UI["KameraScreen<br/>ref.watch → workflow switch로 화면 선택"] -- "setDomain / takePhoto /<br/>sendQuestion / previousStep" --> Notifier
  Notifier -- "KameraState" --> UI
  UI -. "ref.listen → 에러 다이얼로그" .-> Notifier
```

**① 상태는 불변 객체 하나로**

현재 단계(`workflow`), 선택한 카테고리, 이미지 경로, 질문, 응답, 에러, 피드백을 Freezed 불변 객체 `KameraState` 하나에 담고, 단계는 enum으로 정의했습니다.

```dart
enum KameraWorkflow { domain, camera, loading, question, answer }
```

**② 단계 전이는 notifier 메서드에서만**

촬영, 갤러리 선택, 질문 전송, 뒤로가기 모두 notifier 메서드가 `workflow`를 바꿉니다. 같은 기능이라도 일반/빠른 카메라에 따라 다음 단계가 다르면 그것도 notifier가 판단합니다.

```dart
void getImage(XFile file) {
  state = state.copyWith(
    imagePath: file.path,
    // 빠른 카메라는 질문 선택 없이 바로 분석
    workflow: context == KameraContext.quick ? KameraWorkflow.loading : KameraWorkflow.question,
  );
}
```

**③ 폴링과 생명주기 관리**

- `family(KameraContext)`: 일반/빠른 카메라가 **같은 로직을 쓰되 상태는 따로** 갖습니다.
- `keepAlive`: 탭을 옮겨도 분석 진행 상태가 유지됩니다.
- 폴링은 응답 ID가 바뀌었거나 중단된 경우 결과를 버려, 이전 요청의 늦은 응답이 새 화면을 덮어쓰지 않게 했습니다.
- 인증 상태를 구독해, 분석 대기 중에 로그아웃하면 폴링을 멈추고 상태를 초기화합니다.

```dart
void _scheduleNextPoll(int responseId) {
  if (!_isPolling || state.aiResponseId != responseId) return;

  _pollingTimer = Timer(const Duration(seconds: 1), () async {
    await _fetchResponse(responseId); // 응답을 받은 뒤 다음 조회 예약
    _scheduleNextPoll(responseId);
  });
}
```

`Timer.periodic` 대신 응답을 받은 뒤 다음 조회를 예약하는 방식이라, 네트워크가 느려도 요청이 겹쳐 쌓이지 않습니다. 이 동작은 `kamera_polling_test`로 검증합니다.

**④ 화면은 상태에 따라 그리기만**

`KameraScreen`은 `ref.watch`로 상태를 구독해 `workflow` 값에 맞는 위젯만 고릅니다. 에러는 `ref.listen`으로 받아 다이얼로그만 띄우고, 시스템 뒤로가기는 `PopScope`에서 `notifier.previousStep()`으로 연결합니다.

```dart
switch (workflow) {
  case KameraWorkflow.domain:   return /* 카테고리 선택 화면 위젯 */;
  case KameraWorkflow.camera:   return /* 카메라 프리뷰 화면 위젯 */;
  case KameraWorkflow.question: return /* 질문 선택 화면 위젯 */;
  case KameraWorkflow.loading:  return /* 로딩 표시 */;
  case KameraWorkflow.answer:   return /* 분석 응답 표시 화면 위젯 */;
}
```

### 결과

- 화면은 `workflow` 값 하나로 어떤 UI를 보여줄지 결정합니다. 시스템 뒤로가기도 `previousStep()` 한 줄로 연결됩니다.
- 일반/빠른 카메라가 같은 notifier를 `family`로 공유해 로직 중복이 없습니다.
- 폴링·로그아웃·재시도처럼 시간에 따라 바뀌는 처리가 위젯 생명주기와 분리되어, 탭 이동이나 화면 재생성에도 상태가 유지됩니다.

---

## 3. 목록 페이지네이션 공통화

> 공통 모듈 3개 + 테스트 추가 → 현재 6개 목록에서 사용

### 문제

지도의 매장 목록, 매장별 혜택(offer) 목록, 팔로잉 목록처럼 서버에서 페이지 단위로 받는 목록이 늘어나면서, 각 notifier가 페이지 번호와 요청 중 여부를 **자체 필드로** 따로 관리하고 있었습니다.

이 방식에는 아래 문제가 있었습니다.

- **같은 코드의 반복**: 다음 페이지 요청, 중복 요청 방지, 마지막 페이지 판단, 목록 이어 붙이기를 목록마다 다시 작성
- **조회 조건이 바뀔 때 어긋남**: 지도 영역이나 검색어가 바뀌어 목록을 처음부터 다시 받아도, notifier 필드인 `_page`는 함께 초기화되지 않을 수 있음
- **늦게 도착한 응답**: 다음 페이지를 요청한 사이 조건이 바뀌면, 이전 조건의 응답이 새 목록 뒤에 붙음
- **실패 처리**: 다음 페이지 요청이 실패하면 스크롤할 때마다 같은 요청을 계속 반복

### 개선 내용

> **페이지 정보는 상태(state)에 두고, "다음 페이지 이어받기"는 mixin 하나로, "언제 요청할지"는 스크롤 감지 위젯 하나로 나눈다.**

```mermaid
flowchart LR
  L["PaginatedScrollListener<br/>(하단 근처면 onNearEnd)"] -->|fetchNextPage| M["PaginatedNotifier mixin<br/>(중복 방지 · 늦은 응답 폐기 · 실패 표시)"]
  M -->|"fetchPage(page)"| N["각 목록 notifier<br/>(조회 조건 + API 호출만)"]
  M -->|state| S["PageState&lt;T&gt;<br/>items · page · isLast · loadMoreFailed"]
  S --> F["PaginationFooter<br/>(로딩 / 재시도 버튼)"]
```

**① 페이지 정보를 state로**

페이지 번호, 마지막 여부, 실패 여부를 notifier 필드가 아니라 불변 상태 `PageState<T>`에 넣었습니다. 조회 조건이 바뀌어 `build()`가 다시 실행되면 페이지 정보도 **자동으로 함께 초기화**됩니다.

**② 이어받기 로직은 mixin 하나로**

다음 페이지 요청, 중복 요청 방지, 늦은 응답 폐기, 실패 표시를 `PaginatedNotifier` mixin 하나에서 처리합니다.

중복 요청 방지를 `bool` 플래그가 아니라 **"요청을 시작한 state 인스턴스"**로 판단한 것이 핵심입니다. bool이었다면 요청 도중 목록이 새로고침될 때 이전 요청이 끝날 때까지 새 목록이 다음 페이지를 받지 못합니다. state를 비교하면 새 state에서는 바로 요청할 수 있고, 이전 요청의 응답은 자연스럽게 버려집니다.

**③ 목록별로는 조회 조건과 API 호출만**

각 목록 notifier는 `build()`에서 조회 조건(지도 영역, 검색어, 대상 id 등)을 캡처하고, 그 조건으로 `fetchPage(page)` 하나만 구현합니다. 새 목록을 추가할 때 페이지 처리 로직을 다시 작성할 필요가 없습니다.

서버가 offset 기반이라 페이지 사이에 데이터가 바뀌면 같은 항목이 다시 내려올 수 있습니다. 팔로잉 목록처럼 그럴 가능성이 있는 목록만 `mergePage`를 override해 중복을 거릅니다.

**④ 화면은 스크롤 감지 위젯과 하단 표시만**

`PaginatedScrollListener`는 스크롤 컨트롤러를 공유하지 않고 스크롤 알림만 듣습니다. 그래서 지도 바텀시트처럼 바깥 `CustomScrollView`에 sliver로 들어가는 목록에도 그대로 쓸 수 있습니다. 목록이 화면보다 짧아 스크롤이 생기지 않는 경우에도 레이아웃 변경 알림으로 다음 페이지를 요청합니다. 여러 번 호출돼도 mixin이 중복을 막기 때문에 위젯은 조건을 신경 쓰지 않습니다.

**⑤ 테스트**

`pagination_test`에서 동작 규칙을 테스트로 고정했습니다.

- 다음 페이지를 이어 붙이고 서버의 마지막 여부를 따른다
- 같은 state에서 동시에 여러 번 불려도 요청은 한 번만 간다
- 다음 페이지는 `build` 시점에 캡처한 조건(지도 영역)으로 요청한다
- 요청 도중 새로고침되면 이전 조건의 응답은 버린다
- 실패하면 목록은 유지하고 자동 재시도하지 않으며, `retryNextPage`로 이어간다
- 스크롤이 생기지 않는 짧은 목록이면 바로 다음 페이지를 요청한다

### 결과

|                        | Before                                  | After                                                |
| ---------------------- | --------------------------------------- | ---------------------------------------------------- |
| 페이지 상태            | notifier 필드(`_page`, `_isProcessing`) | `PageState<T>` — 조건 변경 시 자동 초기화            |
| 중복 요청 방지         | 목록마다 bool 플래그                    | mixin에서 state 인스턴스로 판단                      |
| 조건 변경 중 늦은 응답 | 새 목록 뒤에 붙을 수 있음               | 폐기                                                 |
| 다음 페이지 실패       | 스크롤마다 재요청                       | 실패 표시 + 재시도 버튼                              |
| 새 목록 추가           | 페이지 로직 다시 작성                   | `fetchPage` 하나 구현                                |
| 적용 범위              | —                                       | 매장·혜택·팔로잉·리뷰·내 댓글·사용자 게시글 목록 6곳 |

---

## 4. 동시 401 응답의 토큰 재발급 처리

### 문제

화면 하나가 동시에 여러 API를 호출하는데, access token이 만료되면 모든 요청이 동시에 401을 받습니다. 요청마다 재발급을 시도하면 refresh token이 여러 번 사용되어 일부가 실패하고, 사용자가 로그아웃됩니다.

### 개선 내용

진행 중인 재발급 작업을 `Future` 하나로 들고 있다가, 뒤이어 401을 받은 요청은 새로 재발급하지 않고 그 결과를 기다리게 했습니다. 재시도는 `extra['isRetry']` 표시로 1회만 허용해 무한 반복을 막았습니다.

```dart
class AuthInterceptor extends Interceptor {
  Future<void>? _refreshFuture;

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    // 이미 한 번 재시도한 요청이면 더 시도하지 않음
    if (err.requestOptions.extra['isRetry'] == true) {
      return handler.next(err);
    }

    if (err.response?.statusCode == 401) {
      try {
        if (_refreshFuture != null) {
          await _refreshFuture;            // 진행 중인 재발급 결과를 공유
        } else {
          _refreshFuture = _reissueToken();
          await _refreshFuture;
        }

        final options = err.requestOptions;
        options.headers['Authorization'] = 'Bearer $newAccessToken';
        options.extra['isRetry'] = true;

        final retryResponse = await dio.fetch(options);
        return handler.resolve(retryResponse);
      } catch (e) {
        // 요청 자체가 취소된 경우는 로그아웃하지 않음
        if (e is DioException && CancelToken.isCancel(e)) {
          return handler.reject(e);
        }
        ref.read(authProvider.notifier).logout(); // 재발급 실패 → 강제 로그아웃
        return handler.reject(err);
      } finally {
        _refreshFuture = null;
      }
    }
    return handler.next(err);
  }
}
```

<sub>※ 토큰 저장소 접근, 로깅 부분은 생략</sub>

### 남은 한계와 다음 개선 방향

재발급이 성공했는데도 드물게 강제 로그아웃되는 문제가 남아 있어, 원인 후보와 해결 방향을 인수인계 문서에 기록했습니다.

- `catch`가 **재발급 실패**와 **재발급 후 재시도 요청의 실패**(타임아웃, 다른 4xx/5xx)를 구분하지 않고 모두 로그아웃으로 처리합니다.
- 각 요청의 `finally`가 공유 `Future`를 비우기 때문에, 재발급 직후 도착한 401이 재발급을 한 번 더 시작할 수 있습니다.
- 개선 방향: 재발급 실패일 때만 로그아웃하고, 재시도 실패는 해당 요청의 에러로만 돌려주도록 두 경로를 분리합니다.

---

## 5. 회고: 남은 기술 부채와 개선 방향

출시 이후 운영하면서 드러난 구조적 한계를 정리하고, 원인과 개선 방향을 인수인계 문서(기술 부채 항목)에 남겼습니다. 그중 상태 관리와 관련된 세 가지와, 디자인 시스템 코드와 관련된 한 가지입니다.

**① 서버 데이터의 단일 원본(Single Source of Truth)이 없음**

- 화면 단위로 상태를 두는 구조로 시작해, 여러 화면이 같은 서버 데이터를 쓰게 되면서 각 화면의 provider가 같은 데이터를 따로 들고 있게 되었습니다.
- 한 화면에서 값을 바꾸면 같은 데이터를 가진 다른 provider를 직접 새로고침해야 하고, 빠뜨리면 이전 값이 남습니다. 좋아요 수처럼 낙관적으로 갱신하는 값도 provider마다 계산과 실패 시 되돌리기가 따로 구현되어 있습니다.
- 화면을 벗어나도 상태를 유지하려고 `keepAlive`로 둔 provider가 전체 156개 중 52개로 늘었는데, 이것도 같은 원인에서 나온 우회책입니다.
- 개선 방향: 데이터별로 원본을 한 곳에 두고, 화면 provider는 그 원본에서 필요한 값을 파생해 쓰는 구조로 옮깁니다.

**② 화면 간 대상 전달에 전역 provider 사용**

- 선택한 큐레이션·매장을 전역 provider에 담아 다음 화면이 읽는 곳이 있어, 마지막 선택 값으로 덮어써질 수 있습니다.
- 큐레이션 피드에서는 이 선택값과 목록 상태가 분리되어, 목록에 없는 항목의 좋아요·숨김이 반영되지 않는 문제가 생길 수 있습니다.
- 개선 방향: 대상 id를 provider의 family 인자로 넘기고, 목록 조회 조건에서 화면 구분 값을 없애 앞 화면의 목록 상태를 그대로 이어받게 합니다.

**③ Repository를 거치지 않는 API 호출**

- 일부 provider가 공용 Dio로 서버를 직접 호출합니다. Repository에 Dio를 주입하는 방식으로 옮기는 리팩토링을 진행했지만, 범위가 넓어 일부 영역에만 적용했습니다.
- 개선 방향: 남은 영역을 Repository 패턴으로 옮겨, 테스트에서 Mock으로 바꿔 끼울 수 있게 합니다.

**④ 타이포그래피가 Material `TextTheme` 이름에 묶여 있음**

- 초기에 시안의 글꼴 스타일을 Material `TextTheme` 15단계에 덮어써 정의했기 때문에, 스타일 이름과 실제 용도·크기가 맞지 않습니다. 예를 들어 `labelLarge`는 12px이고, `bodyLarge` 하나를 굵기만 바꿔 Headline1·Headline2·Body 세 용도로 쓰고 있습니다.
- 화면에서는 `Theme.of(context).textTheme.bodyLarge`처럼 `BuildContext`를 거쳐야만 스타일을 꺼낼 수 있습니다.
- 색상은 같은 방향으로 먼저 정리했습니다. 처음에는 `theme().primary`처럼 호출할 때마다 테마 인스턴스를 만들어 접근했는데, 이를 `KoinColor.primary` 같은 정적 클래스의 컴파일 타임 상수로 옮겨 `const` 위젯에서도 쓸 수 있게 했습니다. 다만 기존 방식이 아직 175곳 남아 있어, 수정할 때 함께 바꾸도록 기록해 두었습니다.
- 개선 방향: 리디자인으로 타이포그래피를 약 5단계 위계로 줄이는 시점에, 색상처럼 용도 이름을 가진 정적 클래스(예: `KoinTextStyle.title`, `KoinTextStyle.body`)로 옮깁니다. Material 이름에 묶이지 않고, `BuildContext` 없이 상수로 참조할 수 있습니다.

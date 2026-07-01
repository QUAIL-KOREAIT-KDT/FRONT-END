# 팡팡팡 FRONT-END 변경사항 및 Play Store 배포 요청 가이드

작성일: 2026-07-01

## 문서 목적

이 문서는 프론트 담당 개발자에게 전달하기 위한 변경사항 설명서다. 현재 앱은 이미 Play Store에 배포되어 있으므로, 다음 앱 버전은 운영 백엔드의 구버전/새버전 차이를 모두 견딜 수 있어야 한다.

이번 프론트 변경의 핵심은 다음과 같다.

- 새 백엔드 endpoint를 우선 사용한다.
- 운영 백엔드가 아직 구버전이면 기존 endpoint로 자동 fallback한다.
- 운영 빌드는 반드시 `PRODUCTION=true`로 만든다.
- 개발 로그인은 명시적으로 허용한 개발 빌드에서만 사용한다.
- API 실패 시 일부 화면이 완전히 깨지지 않도록 fallback을 유지한다.

## 주요 변경사항

### 1. API fallback helper 추가

변경 파일:

- `lib/services/api_service.dart`

추가 개념:

```dart
getWithFallback('/new-endpoint', '/old-endpoint')
```

동작:

1. 새 endpoint를 먼저 호출한다.
2. 서버가 `404`, `405`, `501`을 반환하면 아직 새 endpoint를 지원하지 않는 것으로 판단한다.
3. 기존 endpoint로 다시 호출한다.

왜 했는가:

프론트 앱은 Play Store 심사/배포 지연이 있다. 새 앱이 배포되더라도 일부 사용자는 구버전 백엔드를 보거나, 백엔드 배포 순서가 어긋날 수 있다. 이때 화면이 깨지지 않도록 하기 위한 호환성 장치다.

### 2. 내 정보 조회 endpoint 이중화

변경 파일:

- `lib/services/user_service.dart`

변경:

- 우선 호출: `/users/me-safe`
- fallback 호출: `/users/me`

왜 했는가:

새 백엔드는 더 안전한 응답 모델을 제공하지만, 기존 백엔드는 `/users/me-safe`가 없을 수 있다. 새 앱이 두 환경 모두에서 동작하도록 하기 위해서다.

추가 보완:

- `/users/me-safe` 응답에 `kakao_id`가 없어도 앱이 파싱되도록 처리
- `output_address`, `region_address`, `address` 순서로 주소 표시 fallback

### 3. 도감/운세 화면 fallback 유지

변경 파일:

- `lib/services/dictionary_service.dart`
- `lib/services/fortune_service.dart`

변경:

- API 실패 시 앱 화면이 완전히 깨지지 않도록 기존 dummy fallback을 유지
- 에러 로그에는 응답 body 대신 status code만 남김

왜 했는가:

운영 DB/S3/API가 잠깐 흔들릴 때 사용자가 빈 화면이나 앱 오류를 보는 것을 줄이기 위해서다. 특히 Play Store 앱은 즉시 hotfix가 어렵기 때문에 화면 fallback이 중요하다.

### 4. 개발 로그인 정책 강화

변경 파일:

- `lib/providers/auth_provider.dart`

변경:

- 기존에는 비운영 빌드에서 개발 로그인을 자동 사용할 수 있었다.
- 이제는 `ALLOW_DEV_LOGIN=true`를 명시한 개발 빌드에서만 개발 로그인을 사용한다.

왜 했는가:

Play Store 배포 앱이 실수로 개발 로그인 경로를 사용하지 않도록 하기 위해서다.

### 5. 운영 빌드 cleartext 차단

변경 파일:

- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/debug/AndroidManifest.xml`

변경:

- 운영 main manifest: `android:usesCleartextTraffic="false"`
- debug manifest: `android:usesCleartextTraffic="true"`

왜 했는가:

운영 앱은 HTTPS API만 사용해야 하고, 로컬 개발에서만 HTTP API를 허용해야 하기 때문이다.

### 6. 알림 초기화 안정화

변경 파일:

- `lib/main.dart`
- `lib/providers/auth_provider.dart`
- `lib/services/notification_service.dart`

변경:

- 알림 초기화가 앱 시작을 오래 막지 않도록 timeout 처리
- FCM 토큰 등록 실패가 로그인 전체 실패로 이어지지 않게 처리
- JWT가 없으면 닉네임 조회를 건너뜀

왜 했는가:

Firebase/FCM 환경이 불안정해도 앱 로그인과 기본 화면 진입은 유지되어야 하기 때문이다.

## 프론트 담당자 작업 가이드

### 1. 코드 수령 후 확인

먼저 변경 브랜치를 pull한다.

```bash
git pull
flutter pub get
```

주의:

현재 `pubspec.lock` 변경이 포함되어 있다. 담당자 로컬 Flutter 버전과 맞지 않으면 lock 파일이 다시 바뀔 수 있으므로, 빌드 담당 환경에서 한 번 고정해야 한다.

### 2. 운영 빌드 명령

Play Store 업로드용 Android App Bundle은 반드시 운영 flag를 포함해서 빌드한다.

```bash
flutter build appbundle --dart-define=PRODUCTION=true
```

개발 로그인 테스트가 필요한 로컬 빌드에서만 아래처럼 사용한다.

```bash
flutter run --dart-define=ALLOW_DEV_LOGIN=true
```

Play Store 빌드에는 `ALLOW_DEV_LOGIN=true`를 넣지 않는다.

### 3. 배포 전 필수 테스트

운영 API 기준으로 확인한다.

- 카카오 로그인
- 홈 화면
- 곰팡이 진단
- 진단 결과
- 도감 목록
- 마이페이지 진단 기록
- 운세/게임
- 알림 권한 허용/거부 시 앱 진입

### 4. 구버전/새버전 백엔드 호환 확인

다음 케이스를 모두 생각해야 한다.

| 상황 | 기대 동작 |
| --- | --- |
| 새 프론트 + 새 백엔드 | `/users/me-safe` 사용 |
| 새 프론트 + 구 백엔드 | `/users/me-safe` 실패 후 `/users/me` fallback |
| 구 프론트 + 새 백엔드 | 기존 `/users/me`, `/search/query` 계속 지원 |
| 구 프론트 + 구 백엔드 | 기존 동작 유지 |

### 5. Play Store 배포 요청 메시지 예시

```text
팡팡팡 프론트 신규 버전 배포 요청드립니다.

주요 변경:
- 새 백엔드 endpoint 우선 사용 및 구 백엔드 fallback 추가
- 운영 빌드에서 cleartext HTTP 차단
- 개발 로그인은 명시적 개발 빌드에서만 허용
- 알림/FCM 초기화 실패가 앱 진입을 막지 않도록 보완
- 도감/운세 API 실패 시 화면 fallback 유지

빌드 시 반드시 아래 옵션을 포함해주세요.
flutter build appbundle --dart-define=PRODUCTION=true

주의:
- Play Store 빌드에는 ALLOW_DEV_LOGIN=true를 넣지 말아주세요.
- 배포 전 카카오 로그인, 홈, 진단, 도감, 마이페이지, 게임을 운영 API 기준으로 확인해주세요.
```

## 배포 타이밍

권장 순서:

1. 백엔드 호환 버전을 먼저 운영 배포한다.
2. 운영 API smoke test를 통과시킨다.
3. 프론트 담당자가 위 빌드 옵션으로 새 앱을 빌드한다.
4. Play Store 내부 테스트 또는 프로덕션 배포를 진행한다.
5. 새 앱 배포가 안정화될 때까지 백엔드 old endpoint를 제거하지 않는다.

## 롤백

앱 배포 후 문제가 있으면 Play Store에서 이전 안정 버전으로 되돌리거나 새 hotfix 버전을 올린다. 백엔드는 old endpoint를 유지하므로, 프론트 rollback 시에도 기존 앱 동작은 유지되어야 한다.

## 결론

프론트는 지금 바로 운영에 반영되는 구조가 아니므로, 백엔드 호환 배포가 먼저 완료된 뒤 Play Store 담당자에게 배포 요청하는 것이 가장 안전하다. 이번 프론트 변경은 새 백엔드 기능을 쓰기 위한 준비이면서도, 구 백엔드와 기존 출시 앱 흐름을 같이 고려한 호환성 패치다.

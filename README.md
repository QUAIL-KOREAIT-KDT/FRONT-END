# 팡팡팡 FRONT

> Play Store 출시를 기준으로 운영되는 Flutter 모바일 앱입니다. 카카오 로그인, AI 곰팡이 진단, 실내 위험도, 곰팡이 사전, 마이페이지, 알림, 사과게임을 하나의 생활 관리 경험으로 연결합니다.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Kakao](https://img.shields.io/badge/Kakao-Login-FFCD00?style=for-the-badge&logo=kakao&logoColor=111)
![Firebase](https://img.shields.io/badge/Firebase-FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=111)

<p align="center">
  <img src="docs/assets/screenshots/app-home.png" width="220" alt="팡팡팡 모바일 홈" />
  <img src="docs/assets/screenshots/app-diagnosis-result.png" width="220" alt="AI 진단 결과" />
  <img src="docs/assets/screenshots/app-mypage.png" width="220" alt="마이페이지 진단 기록" />
</p>

## 서비스 개요

팡팡팡 모바일 앱은 사용자가 곰팡이 사진을 촬영하거나 업로드하면 FastAPI 백엔드가 이미지를 분석하고, S3에 원본/분석 이미지를 저장하며, MySQL에 진단 기록을 남기는 end-to-end 앱입니다. 사용자는 진단 결과뿐 아니라 현재 집의 곰팡이 위험도, 환기 추천, 곰팡이 사전, 알림, 미니게임까지 한 앱에서 관리할 수 있습니다.

## 실제 화면

### 홈: 오늘의 곰팡이 위험도

사용자 주소와 날씨/온습도 데이터를 바탕으로 곰팡이 위험도를 보여줍니다. 캐릭터와 게이지를 함께 사용해 상태를 직관적으로 파악할 수 있습니다.

<p align="center">
  <img src="docs/assets/screenshots/app-home.png" width="300" alt="오늘의 곰팡이 위험도 화면" />
</p>

### AI 진단

카메라 촬영 또는 앨범 이미지 선택 후 발생 위치를 지정해 진단을 요청합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-diagnosis.png" width="300" alt="AI 진단 업로드 화면" />
</p>

### 진단 결과

AI 분류 결과, 신뢰도, 감지 영역, 곰팡이 설명, 주요 발생 장소와 해결 가이드를 표시합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-diagnosis-result.png" width="300" alt="AI 진단 결과 화면" />
</p>

### 곰팡이 사전

백엔드 DB와 S3 이미지 기반으로 곰팡이 종류별 이미지, 설명, 위험도, 제거/예방 정보를 제공합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-dictionary.png" width="300" alt="곰팡이 사전 화면" />
</p>

### 마이페이지

사용자 프로필과 진단 기록을 조회하고, 진단 상세 모달에서 저장된 결과를 다시 확인할 수 있습니다.

<p align="center">
  <img src="docs/assets/screenshots/app-mypage.png" width="300" alt="마이페이지 진단 기록" />
</p>

### 사과게임

진단/관리 기능 외에도 사용자가 앱에 가볍게 재방문할 수 있도록 사과게임과 랭킹 경험을 제공합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-game.png" width="300" alt="사과게임 화면" />
</p>

## 주요 기능

| 영역 | 구현 내용 |
| --- | --- |
| 인증 | Kakao SDK 로그인, JWT/Refresh Token 저장, 로그아웃 |
| 온보딩 | 사용자 닉네임, 주소, 주거 환경 정보 저장 |
| 홈 | 날씨/온습도 기반 곰팡이 위험도, 환기 추천, 캐릭터 상태 표시 |
| AI 진단 | 카메라/앨범 이미지 선택, 위치 선택, FastAPI 진단 요청 |
| 진단 결과 | AI 분류, 신뢰도, Grad-CAM/Bounding Box, RAG 기반 해결 방법 |
| 진단 기록 | MySQL에 저장된 진단 이력 조회, 상세 모달, 삭제 |
| 곰팡이 사전 | S3 이미지와 DB 설명 기반 도감 UI |
| 알림 | Firebase Cloud Messaging 기반 위험도 알림 |
| IoT | Tuya Cloud 연동을 위한 기기 조회/제어 화면 구조 |
| 사과게임 | 점수 제출, 랭킹 조회, 사용자 리텐션 UX |

## 시스템 아키텍처

```mermaid
flowchart LR
  User[Mobile User] --> Flutter[Flutter App]
  Flutter --> Provider[Provider State]
  Flutter --> Dio[Dio API Client]
  Flutter --> Secure[Secure Storage]
  Dio --> API[FastAPI Backend]

  API --> Kakao[Kakao Login]
  API --> DB[(MySQL)]
  API --> S3[AWS S3]
  API --> Model[ONNX AI Model]
  API --> RAG[Gemini + ChromaDB]
  API --> Weather[KMA Weather API]
  API --> FCM[Firebase FCM]
```

## 프로젝트 구조

```text
lib/
├─ config/          # API 주소, 테마, 앱 상수
├─ models/          # API 응답과 화면 데이터 모델
├─ providers/       # 인증, 사용자, 사전, IoT, 알림 상태 관리
├─ screens/         # 로그인, 홈, 진단, 사전, 마이페이지, 게임 화면
├─ services/        # Dio 기반 API 클라이언트와 도메인별 서비스
└─ widgets/         # 공통 카드, 모달, 메뉴, 게임 UI
```

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| App | Flutter, Dart |
| State | Provider |
| Network | Dio, JWT Interceptor |
| Auth | Kakao Flutter SDK, Flutter Secure Storage |
| Image | image_picker, camera, cached_network_image |
| Notification | firebase_core, firebase_messaging, flutter_local_notifications |
| Location | geolocator, geocoding, kpostal |
| UI | google_fonts, flutter_svg, shimmer |
| Backend | FastAPI, MySQL, AWS S3, ONNX Runtime, Gemini RAG |

## API 연동

| 화면 | 주요 API |
| --- | --- |
| 로그인 | `POST /api/auth/kakao`, `POST /api/auth/refresh`, `POST /api/auth/logout` |
| 홈 | `GET /api/home/info` |
| AI 진단 | `POST /api/diagnosis/predict` |
| 곰팡이 사전 | `GET /api/dictionary/list` |
| 마이페이지 | `GET /api/my_page/diagnosis-history`, `POST /api/my_page/diagnosis-info/` |
| 알림 | `POST /api/notifications/register-token`, `GET /api/notifications/` |
| 게임 | `POST /api/game/score`, `GET /api/game/ranking`, `GET /api/game/my-best` |

## 로컬 실행

```bash
flutter pub get
flutter run -d chrome
```

로컬 백엔드 기준:

```text
http://localhost:8000/api
```

운영 API를 바라보는 QA/릴리즈 빌드:

```bash
flutter build web --no-wasm-dry-run --dart-define=PRODUCTION=true
```

개발 검증에서만 dev-login이 필요할 경우:

```bash
flutter build web --no-wasm-dry-run --dart-define=PRODUCTION=true --dart-define=ALLOW_DEV_LOGIN=true
```

## 배포와 호환성 원칙

- 모바일 앱은 Play Store 심사와 배포 절차가 필요하므로, 백엔드 변경이 먼저 운영 반영되어도 구버전 앱이 깨지면 안 됩니다.
- 기존 앱이 사용하는 `/api/*` 엔드포인트 응답 형태는 유지합니다.
- 신기능이나 더 엄격한 검증은 백엔드 capability 또는 별도 endpoint로 점진 적용합니다.
- 프론트 담당자에게 전달할 때는 변경 이유, 테스트 범위, 필요한 카카오/Firebase 설정, Play Store 반영 전후 확인 항목을 함께 전달합니다.

## 검증 기준

- `flutter analyze`
- `flutter test`
- 카카오 로그인 후 홈/사전/마이페이지/진단 기록 표시 확인
- 이미지 업로드 후 S3 이미지와 DB 기록이 앱에서 표시되는지 확인
- Play Store 배포 전 실제 Android 기기에서 로그인, 권한, 카메라, 알림 권한 확인

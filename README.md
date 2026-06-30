# 팡팡팡 PangPangPang

> AI 곰팡이 진단, 실내 곰팡이 위험도 관리, 진단 이력, 곰팡이 사전, 미니게임을 하나의 사용자 경험으로 연결한 Flutter 기반 생활 케어 서비스

<p align="center">
  <img src="docs/assets/screenshots/app-home.png" width="220" alt="팡팡팡 홈 화면" />
  <img src="docs/assets/screenshots/app-diagnosis-result.png" width="220" alt="AI 진단 결과 화면" />
  <img src="docs/assets/screenshots/app-mypage.png" width="220" alt="진단 이력 화면" />
</p>

## 프로젝트 한 줄 소개

팡팡팡은 사용자가 곰팡이 사진을 촬영하면 AI가 곰팡이 종류와 신뢰도를 분석하고, 분석 결과와 주거 환경 데이터를 기반으로 곰팡이 관리 행동까지 안내하는 모바일 앱입니다. 단순 이미지 분류 데모가 아니라 **실제 운영 API, MySQL, S3 이미지 저장소, 날씨 데이터, RAG 기반 해결 가이드**까지 연결된 end-to-end 서비스로 구성했습니다.

## 왜 만들었나

곰팡이는 발견했을 때 이미 생활 환경에 영향을 주고 있는 경우가 많습니다. 사용자는 “이게 곰팡이인지”, “어떤 곰팡이인지”, “어떻게 처리해야 하는지”, “내 집이 지금 위험한 상태인지”를 한 번에 알기 어렵습니다.

팡팡팡은 이 문제를 다음 흐름으로 풀었습니다.

- 사진 기반 AI 진단으로 곰팡이 유형을 빠르게 확인
- Grad-CAM/Bounding Box로 AI 판단 근거를 시각화
- Gemini + ChromaDB RAG로 곰팡이별 조치 방법 제공
- 위치, 날씨, 주거 정보를 조합해 실내 곰팡이 위험도 계산
- 진단 이력, 사전, 알림, 게임을 통해 재방문 가능한 앱 경험 구성

## 핵심 성과

| 구분 | 구현 내용 |
| --- | --- |
| 실제 서비스 연동 | 운영 서버 `https://pangpangpangs.com/api` 기준으로 로그인, 홈, 사전, 마이페이지, 진단 상세 API 연결 |
| AI 진단 UX | 이미지 업로드, 곰팡이 분류 결과, 신뢰도, Grad-CAM, 해결 방법을 한 화면에서 확인 |
| 데이터 저장 | 원본 이미지, 분석 이미지, 메타데이터를 S3에 저장하고 MySQL 진단 이력과 연결 |
| 상태 관리 | Provider 기반으로 인증, 사용자 정보, 사전, 진단, 알림 상태를 화면 단위로 분리 |
| 운영 감각 | 운영 API와 로컬 QA 빌드를 분리하고, README용 실제 데이터 스크린샷을 Playwright로 검증 |

## 앱 화면

### 홈: 실내 곰팡이 위험도

운영 API의 홈 정보를 받아 사용자의 주소, 날씨, 온습도 기반 곰팡이 위험도를 보여줍니다.

<p align="center">
  <img src="docs/assets/screenshots/app-home.png" width="260" alt="홈 화면" />
</p>

### AI 진단: 촬영/업로드 후 분석

사용자는 사진을 촬영하거나 앨범에서 선택하고, 곰팡이가 발생한 위치를 선택해 진단을 요청합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-diagnosis.png" width="260" alt="진단 화면" />
</p>

### 진단 결과: AI 판단 근거와 해결 가이드

운영 DB에 저장된 진단 상세 데이터를 기반으로 곰팡이 종류, 신뢰도, 시각화 이미지, 조치 방법을 표시합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-diagnosis-result.png" width="260" alt="진단 결과 화면" />
</p>

### 곰팡이 사전: S3 이미지 기반 도감

백엔드 사전 API와 S3 이미지를 연결해 곰팡이 유형별 대표 이미지와 설명을 제공합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-dictionary.png" width="260" alt="곰팡이 사전 화면" />
</p>

### 마이페이지: 진단 이력 관리

운영 DB의 사용자 진단 기록을 조회하고, 상세 결과 확인과 기록 관리를 할 수 있습니다.

<p align="center">
  <img src="docs/assets/screenshots/app-mypage.png" width="260" alt="마이페이지 화면" />
</p>

### 미니게임: 앱 체류 경험

진단과 관리 기능 외에도 사용자가 앱에 가볍게 재방문할 수 있도록 곰팡이 팡 미니게임을 제공합니다.

<p align="center">
  <img src="docs/assets/screenshots/app-game.png" width="260" alt="곰팡이 팡 게임 화면" />
</p>

## 시스템 아키텍처

```mermaid
flowchart LR
  User[User] --> App[Flutter App]
  App --> Dio[Dio API Client]
  Dio --> API[FastAPI Backend]

  API --> Auth[Kakao Login / JWT]
  API --> DB[(MySQL)]
  API --> S3[AWS S3]
  API --> Model[EfficientNet-B0 ONNX]
  API --> RAG[Gemini + ChromaDB]
  API --> Weather[KMA Weather API]
  API --> FCM[Firebase Cloud Messaging]
  API --> IoT[Tuya Cloud IoT]

  Model --> API
  RAG --> API
```

## 프론트엔드 구조

```text
lib/
├─ config/          # 라우팅, 테마, 상수, 앱 아이콘
├─ models/          # API 응답 및 화면 데이터 모델
├─ providers/       # 인증, 사용자, 사전, IoT 등 상태 관리
├─ screens/         # 로그인, 홈, 진단, 사전, 마이페이지, 게임 화면
├─ services/        # Dio 기반 API 클라이언트와 도메인별 서비스
└─ widgets/         # 공통 UI, 모달, 메뉴, 게임 위젯
```

## 기술 스택

| 영역 | 사용 기술 | 역할 |
| --- | --- | --- |
| App | Flutter, Dart | Android/iOS/Web 대응 앱 UI |
| State | Provider | 인증, 사용자, 사전, IoT, 알림 상태 관리 |
| Network | Dio | JWT 인터셉터, API 요청/응답 처리 |
| Auth | Kakao SDK, JWT, Flutter Secure Storage | 카카오 로그인과 토큰 저장 |
| Notification | Firebase Messaging | 곰팡이 위험도 기반 푸시 알림 |
| Backend | FastAPI, SQLAlchemy Async, MySQL | REST API, 사용자/진단/날씨 데이터 관리 |
| AI | EfficientNet-B0, ONNX Runtime, OpenCV | 곰팡이 이미지 분류와 시각화 |
| RAG | Gemini, ChromaDB | 곰팡이별 해결 가이드 생성 |
| Infra | AWS EC2, Nginx, Docker, S3 | 운영 배포와 이미지 저장 |

## 구현 기능

### 인증과 사용자 흐름

- 카카오 로그인 및 JWT 기반 인증
- Refresh Token을 통한 토큰 갱신
- 개발/QA 환경용 dev-login 플로우
- 사용자 온보딩, 주소/주거 정보 저장
- 로그인 상태에 따른 Splash → Login/Home 분기

### AI 곰팡이 진단

- 촬영 또는 앨범 이미지 선택
- 발생 장소 선택 후 진단 요청
- AI 분류 결과와 신뢰도 표시
- Grad-CAM 및 Bounding Box 기반 시각화
- RAG 기반 해결 방법 표시
- 진단 결과 DB 저장 및 S3 이미지 연동

### 홈 위험도 관리

- 사용자 주거 정보와 날씨 데이터를 조합한 곰팡이 위험도 표시
- 시간대별 최저/최고 위험도 표시
- 온도, 습도, 강수 상태 기반 생활 가이드 제공
- 캐릭터와 상태 뱃지로 직관적인 위험도 UX 구성

### 곰팡이 사전

- 곰팡이 종류별 대표 이미지와 설명 제공
- 하위 유형 개수 표시
- S3 이미지 URL 기반 카드 UI 렌더링
- 검색/RAG 기능 확장 가능한 구조

### 마이페이지

- 사용자 정보 조회
- 진단 기록 목록 조회
- 진단 상세 모달 제공
- 위치, 날짜, 진단 결과, 이미지 기반 기록 관리

### 게임과 재방문 요소

- 드래그 기반 곰팡이 제거 미니게임
- 랭킹/점수 API와 연결 가능한 게임 화면 구조
- 진단 중심 앱에 가벼운 리텐션 요소 추가

## API 연동 예시

| 화면 | 주요 API |
| --- | --- |
| 로그인 | `POST /api/auth/kakao`, `POST /api/auth/dev-login` |
| 홈 | `GET /api/home/info` |
| 진단 | `POST /api/diagnosis/predict` |
| 사전 | `GET /api/dictionary/list` |
| 마이페이지 | `GET /api/my_page/diagnosis-history`, `POST /api/my_page/diagnosis-info/` |
| 알림 | `GET /api/notifications/`, `POST /api/notifications/register-token` |
| 게임 | `POST /api/game/score`, `GET /api/game/ranking` |

## 로컬 실행

```bash
flutter pub get
flutter run -d chrome
```

개발 모드에서는 기본적으로 로컬 백엔드를 사용합니다.

```text
http://localhost:8000/api
```

운영 API를 바라보는 QA 빌드는 다음처럼 실행합니다.

```bash
flutter build web --no-wasm-dry-run --dart-define=PRODUCTION=true
```

문서/QA 캡처처럼 운영 API를 보면서 개발 로그인만 허용해야 할 때는 다음 플래그를 함께 사용합니다.

```bash
flutter build web --no-wasm-dry-run --dart-define=PRODUCTION=true --dart-define=ALLOW_DEV_LOGIN=true
```

## 배포 흐름

현재 프로젝트 운영 방식은 다음과 같이 분리되어 있습니다.

| 영역 | 방식 |
| --- | --- |
| Backend | EC2 접속 후 `git pull` 및 Docker 컨테이너 재시작 |
| Frontend | 로컬에서 수정/검증 후 담당 개발자에게 적용 요청 |
| Runtime | Nginx가 HTTPS 트래픽을 받고 FastAPI 앱은 내부 8000번 포트에서 동작 |

## 검증한 내용

- 운영 서버 헬스 체크 정상 응답 확인
- 운영 API 기준 dev-login 성공
- 홈, 사전, 마이페이지, 진단 상세 운영 데이터 렌더링 확인
- S3 이미지가 Flutter Web 화면에 정상 표시되는지 확인
- Playwright 기반 실제 화면 스크린샷 갱신
- Flutter Web 운영 빌드 성공

## 보안 메모

- `.env`, PEM, AWS Key, Firebase Key는 Git에 포함하지 않습니다.
- DB 3306 포트는 외부에 직접 열지 않고 SSH 터널링 또는 서버 내부 접속을 사용합니다.
- 운영 서버 SSH는 Security Group에서 현재 공인 IP의 22번 포트만 제한적으로 허용하는 방식이 안전합니다.

## 프로젝트 링크

- Backend: [QUAIL-KOREAIT-KDT/BACK-END](https://github.com/QUAIL-KOREAIT-KDT/BACK-END)
- Frontend: [QUAIL-KOREAIT-KDT/FRONT-END](https://github.com/QUAIL-KOREAIT-KDT/FRONT-END)
- AI Model: [QUAIL-KOREAIT-KDT/AI_Model](https://github.com/QUAIL-KOREAIT-KDT/AI_Model)

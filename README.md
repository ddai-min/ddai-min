<div align="center">

<h1 align="center">👋 Hi, &nbsp;I'm @ddai-min</h1>

### App Developer (Flutter)

헬스케어 · 보험 도메인에서 4년간 모바일 앱을 만들어 온 Flutter 개발자입니다.

[Portfolio](https://ddai-min.notion.site/13c98497e61380579589c0bd78b6521b) · [Blog](https://velog.io/@tm1016/posts)

</div>

- **네이티브 연동:** 혈당 홈 화면 위젯, 걸음 수 백그라운드 측정, 루팅 · 탈옥 차단을 Kotlin / Swift로 개발
- **구조 전환:** 웹뷰 → 네이티브, GetX → Riverpod, React Native → Flutter
- **배포 자동화:** GitHub Actions · fastlane으로 스토어 배포 자동화 구축

## Work

### (주) 씨아이테크 · 2026.12 ~ ing

- **MyHealth** · AI 통합 건강관리 앱<br>
  <sub>2026.12 ~ ing · 10명</sub>

  - React Native → Flutter 전환 (BLoC / go_router)
  - CGM 혈당 연동 · 혈당 홈 화면 위젯 (iOS / Android) 개발

### (주) 창헬스케어 · 2025.07 ~ 2026.11 (1년 5개월)

- **온N창** · B2B 암 케어 서비스 앱 · [App Store](https://apps.apple.com/kr/app/id6763991418) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.ichc.onand)<br>
  <sub>2026.04 ~ 2026.09 · 10명 · 앱 클라이언트 단독 개발</sub>

  - GitHub Actions · fastlane 기반 배포 자동화 구축

- **웰니스N창** · 만성질환 및 비만 관리 헬스케어 앱 · [App Store](https://apps.apple.com/kr/app/id6753337856) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.ichc.chcwellness)<br>
  <sub>2025.07 ~ 2026.11 · 10명 · 앱 클라이언트 단독 개발</sub>

  - **2.0 리뉴얼:** 주요 화면을 웹뷰 → 네이티브로 전환
  - **구조 전환:** GetX → Riverpod / go_router

### (주) 두베 · 2022.03 ~ 2025.01 (2년 11개월)

- **마이브라운** · 펫 보험 앱 · [App Store](https://apps.apple.com/kr/app/id6740186639) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.mybrown.udada)<br>
  <sub>2024.07 ~ 2025.01 · 20명</sub>

  - **커뮤니티:** 게시글 · 댓글 · 신고, 숏폼 영상 업로드 / 재생
  - **케어:** 펫 케어 기록 · 건강수첩 화면 개발
  - **보험:** 자동갱신 해지 (전자서명) 화면 개발

- **LifelogOne** · 블루투스 기기 연동 헬스케어 앱<br>
  <sub>2023.01 ~ 2023.11 · 10명</sub>

  - **의료기기 SDK 연동 (Platform Channel):** Android (혈당계 · 혈압계 · 체성분계 · 체중계), iOS (혈당계 · 혈압계)
  - **연결 예외 처리:** 페어링 · PIN 입력 오류 · 재연결

- **Alioth V2** · Flutter 엔터프라이즈 개발 가이드 템플릿<br>
  <sub>2022.03 ~ 2025.01 · 7명</sub>

  - UI/UX · 푸시 사내 공통 패키지 설계

## Personal

**따이 커뮤니티** · 게시판 · 실시간 채팅 · 인앱 알림 커뮤니티 앱 · [Repo](https://github.com/ddai-min/ddai_community)<br>
<sub>2025.03 ~ ing · Riverpod · Supabase · go_router</sub>
- Firebase → Supabase 전환 · 신고 / 차단 (RLS)

## Tech Stack

![Flutter](https://img.shields.io/badge/Flutter-02569B.svg?&style=flat-square&logo=Flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2.svg?&style=flat-square&logo=Dart&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF.svg?&style=flat-square&logo=Kotlin&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138.svg?&style=flat-square&logo=Swift&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396.svg?&style=flat-square&logo=openjdk&logoColor=white)

|Category|Stack|
|:------|:------|
|**State**|Riverpod · BLoC · GetX · Provider|
|**Network · Backend**|REST API · Dio · Retrofit · STOMP (WebSocket) · Supabase · Firebase|
|**Native**|Platform Channel (Swift / Kotlin) · WebView 브리지 · 홈 화면 위젯 (WidgetKit / AppWidget)|
|**Healthcare**|HealthKit · Health Connect · Google Fit (Recording API) · CGM · 건강 측정 기기 연동 · 만보기|
|**Deployment**|GitHub Actions · fastlane (match · TestFlight · Play Console) · FVM|

<details>
<summary><b>더 보기</b> · Routing, Architecture, Local Storage, Auth &amp; Security, Graphics, Test</summary>
<br>

|Category|Stack|
|:------|:------|
|**Routing**|go_router (Typed Routes) · auto_route|
|**Architecture**|Feature-first · Domain / Data / Presentation 레이어링 · 사내 공통 패키지 모듈화 · 다중 환경 빌드|
|**Local Storage**|Drift · Hive · sqflite · Secure Storage · SharedPreferences|
|**Auth & Security**|소셜 로그인 (Kakao / Naver / Google / Apple) · 루팅 · 탈옥 탐지 · 화면 캡처 방지 · AES 암호화 · Supabase RLS|
|**Graphics**|CustomPainter · fl_chart · Lottie · SVG|
|**Test**|Unit Test · Widget Test|

</details>

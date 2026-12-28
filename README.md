<div align="center">
  
<h1 align="center">👋 Hi, &nbsp;I'm @ddai-min</h1>

### App Developer (Flutter)

헬스케어 · 보험 도메인에서 4년간 모바일 앱을 만들어 온 Flutter 개발자입니다.<br>
Flutter 앱 개발과 함께 네이티브(Android / iOS) 유지보수, 배포 자동화까지 담당합니다.

[Portfolio](https://ddai-min.notion.site/13c98497e61380579589c0bd78b6521b) · [Blog](https://velog.io/@tm1016/posts)

</div>

<br>

## Work

### (주) 씨아이테크 · 2026.12 ~ ing

**MyHealth** · AI 통합 건강관리 앱<br>
26.12 ~ ing · 10명
- React Native → Flutter 전환 (BLoC / go_router)
- CGM 혈당 연동 · 혈당 홈 화면 위젯 (iOS / Android) 개발

### (주) 창헬스케어 · 2025.07 ~ 2026.11 (1y 5m)

**온N창** · B2B 암 케어 서비스 앱<br>
26.04 ~ 26.09 (6m) · 10명 · [App Store](https://apps.apple.com/kr/app/id6763991418) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.ichc.onand)
- GitHub Actions · fastlane 기반 배포 자동화 구축

**웰니스N창** · 만성질환 및 비만 관리 헬스케어 앱<br>
25.07 ~ 26.11 (1y 5m) · 10명 · [App Store](https://apps.apple.com/kr/app/id6753337856) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.ichc.chcwellness)
- 2.0 리뉴얼: 웹뷰 → 네이티브 전환 (건강분석은 웹뷰 브리지)
- GetX → Riverpod / go_router 마이그레이션

### (주) 두베 · 2022.03 ~ 2025.01 (2y 11m)

**마이브라운** · 펫 보험 앱<br>
24.07 ~ 25.01 (7m) · 20명 · [App Store](https://apps.apple.com/kr/app/id6740186639) · [Google Play](https://play.google.com/store/apps/details?id=kr.co.mybrown.udada)
- 커뮤니티 개발: 게시글 · 댓글 · 신고, 숏폼 영상 업로드 / 재생
- 펫 케어 기록 · 건강수첩 화면 개발
- 보험 자동갱신 해지 (전자서명) · 강제 업데이트 화면 개발

**LifelogOne** · 블루투스 기기 연동 헬스케어 앱<br>
23.01 ~ 23.11 (11m) · 10명
- Platform Channel로 의료기기 SDK 연동: Android (혈당계 · 혈압계 · 체성분계 · 체중계), iOS (혈당계 · 혈압계)
- 페어링 · PIN 입력 오류 · 재연결 등 기기 연결 예외 처리

**Alioth V2** · Flutter 엔터프라이즈 개발 가이드 템플릿<br>
22.03 ~ 25.01 (2y 11m) · 7명
- UI/UX · 푸시 사내 공통 패키지 설계

<br>

## Personal

**따이 홀덤** · 방 코드로 친구와 즐기는 온라인 텍사스 홀덤<br>
26.09 · Flame · Firestore · Firebase Auth · [Play](https://ddai-holdem.web.app) · [Repo](https://github.com/ddai-min/ddai_holdem)
- 보안 규칙으로 홀 카드 보호 · 사이드 팟 정산 · 봇 연습 모드

**따이 클립보드** · macOS 클립보드 히스토리 매니저<br>
26.09 · Riverpod · Drift · Swift · [Repo](https://github.com/ddai-min/ddai_clipboard)

**따이 커뮤니티** · 게시판 · 실시간 채팅 · 인앱 알림 커뮤니티 앱<br>
25.03 ~ ing · Riverpod · Supabase · go_router · [Repo](https://github.com/ddai-min/ddai_community)
- Firebase → Supabase 전환 · 신고 / 차단 (RLS)

<br>

## Tech Stack

  |Category|Stack|
  |------:|:------|
  |<b>Language</b>|  ![Dart](https://img.shields.io/badge/Dart-0175C2.svg?&style=flat-square&logo=Dart&logoColor=white)  ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF.svg?&style=flat-square&logo=Kotlin&logoColor=white)  ![Swift](https://img.shields.io/badge/Swift-F05138.svg?&style=flat-square&logo=Swift&logoColor=white)  ![Java](https://img.shields.io/badge/Java-007396.svg?&style=flat-square&logo=openjdk&logoColor=white)|
  |<b>Framework</b>|  ![Flutter](https://img.shields.io/badge/Flutter-02569B.svg?&style=flat-square&logo=Flutter&logoColor=white)|
  |<b>Platform</b>|  ![Android](https://img.shields.io/badge/Android-3DDC84.svg?&style=flat-square&logo=Android&logoColor=white)  ![iOS](https://img.shields.io/badge/iOS-000000.svg?&style=flat-square&logo=ios&logoColor=white)  ![macOS](https://img.shields.io/badge/macOS-000000.svg?&style=flat-square&logo=macos&logoColor=white)  ![Windows](https://img.shields.io/badge/Windows-0078D4.svg?&style=flat-square)  ![Web](https://img.shields.io/badge/Web-E34F26.svg?&style=flat-square&logo=html5&logoColor=white)|
  |<b>Server</b>|  ![Firebase](https://img.shields.io/badge/Firebase-DD2C00.svg?&style=flat-square&logo=Firebase&logoColor=white)  ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E.svg?&style=flat-square&logo=Supabase&logoColor=white)|

### Flutter

  |Category|Stack|
  |------:|:------|
  |<b>State Management</b>|Riverpod (code generation) · BLoC · GetX · Provider|
  |<b>Architecture</b>|Feature-first · Domain / Data / Presentation 레이어링 · 사내 공통 패키지 모듈화|
  |<b>Routing</b>|go_router (Typed Routes) · auto_route|
  |<b>Network</b>|Dio · Retrofit · STOMP (WebSocket) · REST API · json_serializable|
  |<b>Local Storage</b>|Drift · Hive · sqflite · Secure Storage · SharedPreferences|
  |<b>Auth & Security</b>|소셜 로그인 (Kakao / Naver / Google / Apple) · 루팅 · 탈옥 탐지 · 화면 캡처 방지 · AES 암호화 · Supabase RLS · Firestore Security Rules|
  |<b>Native</b>|Platform Channel (Swift / Kotlin / C++) · WebView 하이브리드 · JS Bridge · 홈 화면 위젯 (WidgetKit / AppWidget)|
  |<b>Healthcare</b>|HealthKit · Health Connect · Google Fit 연동 · 만보기 · 건강 측정 기기 연동 · 연속혈당측정기(CGM) 연동|
  |<b>Graphics</b>|CustomPainter · fl_chart · Lottie · SVG · Flame|
  |<b>Deployment</b>|GitHub Actions · fastlane (match · TestFlight · Play Console) · FVM · 다중 환경 빌드 · Web 배포 (Firebase Hosting)|
  |<b>Test</b>|Unit Test · Widget Test|

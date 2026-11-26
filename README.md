# 모아 · Android 애플리케이션

**모아 커뮤니티의 계정과 게시글을 휴대폰에서 함께 사용하는 Android 앱.**

[모아 웹사이트](https://moapark.com) · [웹 서비스 설명](https://github.com/taewan192/moa-community-intro) · [화면·기능 안내](docs/features-and-pages.md) · [연동·저장 구조](docs/architecture-and-storage.md)

모아는 아르카나 게이밍의 커뮤니티 앱입니다. 관심사별 채널, 글·댓글·투표, 프로필·쪽지·회원 차단을 이용하고, 모바일용 하단 메뉴와 설정, 휴대폰 푸시 알림을 제공합니다.

이곳은 **기능·개발 환경·구현 구조를 설명하는 공개 문서 저장소**입니다. 전체 앱 소스·빌드 산출물·서명키는 별도 비공개 개발 저장소와 배포 환경에서 관리합니다. 문서 기준은 **2026-11-27**, 현재 개발 버전은 **0.3.1**입니다.

## 모바일 화면

| 광장 | 채널과 세부 채널 | 설정 |
| --- | --- | --- |
| ![모바일 광장](assets/mobile-home.jpg) | ![모바일 채널](assets/mobile-channel.jpg) | ![모바일 설정](assets/mobile-settings.jpg) |

위 화면은 격리된 로컬 데모에서 390px 모바일 UI로 촬영했습니다. 실제 Android 기기의 OS 권한 창과 네이티브 푸시 수신 화면은 아래 별도 검증 기록에 있습니다. 브라우저 미리보기에서는 네이티브 알림 스위치가 비활성화됩니다.

## 문서 안내

| 궁금한 내용 | 문서 |
| --- | --- |
| 화면과 기능은 어떻게 구성되나? | [페이지·메뉴·계정·글쓰기·모바일 설정](docs/features-and-pages.md) |
| 네이티브와 웹의 역할은 무엇인가? | [구성 요소·로그인·저장 위치·웹 연동](docs/architecture-and-storage.md) |
| 앱을 꺼도 알림은 어떻게 오나? | [권한·알림 종류·FCM·대기열·로그아웃](docs/notifications.md) |
| 어떤 언어와 환경으로 개발하나? | [Java·SDK·Gradle·빌드·AAB와 검증](docs/development-and-release.md) |
| 서버 DB에는 무엇이 들어 있나? | [웹 서비스의 41개 테이블과 관계도](https://github.com/taewan192/moa-community-intro/blob/main/docs/database.md) |

## 앱 정보와 개발 환경

| 항목 | 현재 프로젝트 설정 |
| --- | --- |
| 휴대폰 표시 이름 | 모아 |
| 버전 | 0.3.1 / versionCode 4 |
| 패키지·Application ID | com.arcanagaming.moa |
| 지원 OS | Android 8.0 이상 / minSdk 26 |
| 대상·컴파일 SDK | targetSdk 36 / compileSdk 36 |
| 네이티브 언어 | Java, 소스·타깃 호환 17 |
| 확인한 빌드 환경 | JDK 21, Android SDK 36, Gradle 8.13, Android Gradle Plugin 8.13.2 |
| 화면 | Android WebView + 앱 전용 HTML·CSS·JavaScript |
| 주요 라이브러리 | AndroidX WebKit 1.14.0, WorkManager 2.10.1, Firebase BoM 35.2.0 / Messaging |
| 서버·DB | 웹과 같은 Node.js HTTPS API / 서버 SQLite |
| 푸시 | Firebase Cloud Messaging 데이터 메시지 / Android 알림 채널 |

네이티브 코드는 Java이고 화면은 모바일 전용 웹 UI를 WebView에 표시하는 구조입니다. Kotlin·Flutter·React Native로 전체 화면을 작성한 앱은 아닙니다.

## 주요 기능

| 구분 | 제공 기능 |
| --- | --- |
| 탐색 | 광장, 전체/세부 채널, 즐겨찾기, 저장한 글, 통합·게시판 검색 |
| 콘텐츠 | 글·댓글·대댓글, 이미지 확대, GIF·영상, 첨부 수정, 글자 서식·접기·표·그래프·투표 |
| 회원 | 기존 계정 로그인, 이메일 인증 가입·복구, 사진·닉네임·레벨·배지·포인트 |
| 소통 | 쪽지함·미확인 수·신고, 차단과 쪽지 수신 제한, 사이트 알림 |
| 프로필 | 본인 활동 목록·달력·히스토리, 타인의 공개 활동 통계 |
| 설정 | 라이트·다크·기기 테마, 읽기 14·16·18px, 계정·서비스 정보 |
| 휴대폰 연동 | 시스템 파일 선택, 영상 전체 화면, 뒤로가기, 시스템 바 테마, 알림 권한 |
| 푸시 | 전체·글 댓글·대댓글·제재·쪽지별 설정, 알림에서 관련 화면 이동 |
| 운영 | 로그인한 운영자의 서버 권한 범위에 맞는 기존 운영 기능 |

하단 메뉴는 **광장 · 채널 · 즐겨찾기 · 저장한 글 · 내 정보**입니다. 모바일 광고는 상단 두 개·하단 두 개로 배치하며 통계와 약관·문의 링크도 모바일에 맞춰 정렬합니다. 세부 채널 이름과 즐겨찾기 별표는 한 묶음으로 유지하고 가로로 탐색합니다.

## 웹과 연결되는 방식

```mermaid
flowchart TD
    Native["Java · MainActivity"] --> UI["WebView · 모바일 HTML/CSS/JS"]
    UI --> API["모아 HTTPS API"]
    Browser["PC 웹 브라우저"] --> API
    API --> DB[("같은 서버 SQLite")]
    API --> FCM["Google FCM"]
    FCM --> Service["네이티브 수신 서비스"]
    Service --> Notification["Android 시스템 알림"]
    Notification --> Native
```

앱과 웹은 같은 계정을 같은 서버에서 조회합니다. 서로 다른 게시글 DB를 복제·동기화하는 방식이 아닙니다. 로그인 쿠키는 앱 WebView에 별도로 보관하므로 외부 Chrome 로그인과 자동 공유되지는 않습니다.

| 데이터 | 기준 저장 위치 |
| --- | --- |
| 회원·글·댓글·쪽지·포인트·권한 | 서버 SQLite |
| 사진·GIF·영상·프로필 이미지 | 서버 SQLite BLOB |
| 로그인 상태 | 앱 WebView 쿠키 |
| 테마·읽기 크기 | WebView LocalStorage |
| 알림 스위치·기기 등록 정보 | 앱 전용 SharedPreferences |
| FCM 토큰·발송 대기/재시도 | 서버 push_devices / push_queue |
| 발송 인증 개인키 | 서버 전용 외부 파일, 앱에 포함하지 않음 |

## 앱이 닫혀 있을 때의 알림

서버가 댓글·대댓글·제재·쪽지 사건을 DB 대기열에 기록하고 FCM으로 전달합니다. 앱은 로그인 계정·종류별 설정·시스템 권한·중복 여부를 확인한 다음 휴대폰 알림으로 표시합니다. 처음 앱에서 수신 여부를 선택하며 Android 13 이상은 시스템 알림 권한을 요청합니다.

전체 알림을 꺼도 개별 선택을 기억합니다. 로그아웃·계정 전환 시 이전 회원에게 온 알림을 차단합니다. 앱 푸시를 끄더라도 사이트 안의 쪽지·알림 기록은 남습니다. Android의 '강제 종료', 오프라인·Google Play 서비스·배터리 정책으로 전달이 지연·제한될 수 있습니다.

## 빌드와 검증 상태

- 0.3.1 개발용 APK와 Google Play 업로드용 **서명 AAB**를 생성·검증했습니다.
- AAB의 패키지·버전·release 설정, Bundle 구조와 서명을 확인했습니다. Google Play 승인·공개 출시 여부는 별도입니다.
- 기존 서버 알림 테스트 10개, Android 표시 테스트 4개 통과 기록이 있습니다.
- 0.3.0에서 앱 프로세스를 종료한 가상 기기로 4종 실제 FCM 수신을 확인했습니다.
- 0.3.1에서 표시 이름 '모아', 개발 APK의 이전 버전 업데이트 서명과 모바일 배치를 확인했습니다.

<details>
<summary>네이티브 알림 설정과 실제 수신 검증 이미지</summary>

![0.3.0 푸시 설정과 실제 FCM 수신 검증](assets/push-settings-and-delivery.png)

위 이미지는 0.3.0 검증 기록이며 현재 버전명은 0.3.1, 휴대폰 표시 이름은 '모아'입니다. 모든 제조사 실기기 검증이나 스토어 승인을 뜻하지 않습니다.

</details>

[기능과 화면 자세히 보기](docs/features-and-pages.md) · [개발·빌드·배포 자세히 보기](docs/development-and-release.md) · [개인정보처리방침](https://moapark.com/privacy)

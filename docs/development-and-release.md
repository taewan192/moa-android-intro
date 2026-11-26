# 개발 환경·빌드·배포와 검증

[앱 소개](../README.md) · [구조·저장](architecture-and-storage.md) · [화면](features-and-pages.md)

## 1. 언어와 도구

| 구분 | 설정·역할 |
| --- | --- |
| Java | Android 네이티브 컨테이너·권한·파일 선택·FCM 수신 |
| HTML / CSS / JavaScript | 서버에서 제공하는 앱 전용 화면 |
| Java 호환 | sourceCompatibility / targetCompatibility 17 |
| 빌드 JDK | 확인한 개발 환경 JDK 21 |
| Gradle Wrapper | 8.13 |
| Android Gradle Plugin | 8.13.2 |
| Android SDK | compileSdk / targetSdk 36, minSdk 26 |
| AndroidX WebKit | 1.14.0, WebView 호환 API·메시지 연결 |
| WorkManager | 2.10.1, 네트워크 조건에 따른 기기 등록 동기화 |
| Firebase BoM | 35.2.0, Firebase Messaging 버전 묶음 |

위 숫자는 프로젝트에 설정된 버전입니다. Kotlin 기반 앱이나 Flutter·React Native 앱이 아니며, Java 언어 호환 버전과 빌드에 쓰는 JDK 버전도 서로 다릅니다.

## 2. 코드 구성

| 파일·영역 | 책임 |
| --- | --- |
| MainActivity.java | WebView, 화면 생명주기, 파일 선택, 전체 화면 영상, 뒤로가기, 네이티브 메시지 연결 |
| MoaApplication.java | 프로세스 시작 때 저장된 공개 Firebase 구성 복원 |
| PushManager.java | 권한·종류별 설정, 토큰·계정·기기 등록, 표시·중복 방지 |
| PushSyncWorker.java | WorkManager 기반 등록 동기화·재시도 |
| MoaMessagingService.java | FCM 토큰 갱신·데이터 메시지 수신 |
| AndroidManifest.xml | 앱 이름, Activity·Service·Application, 인터넷·알림 권한, HTTPS 정책 |
| app/build.gradle | 패키지·버전·SDK·Java 호환·라이브러리 |
| 웹 프로젝트 mobile-app.js / mobile-app.css | 앱용 화면·설정·하단 메뉴·광고·브리지 호출 |

앱 프로젝트와 웹 프로젝트는 역할이 나뉩니다. 커뮤니티 전체 화면을 앱 assets에 복사해 독립 운영하는 구조가 아니라, 모아 HTTPS 서버의 모바일 UI를 불러옵니다.

## 3. 빌드 예시

전체 소스에 접근 가능한 개발자를 위한 예시입니다. 공개 소개 저장소만 복제해서는 실행 파일을 만들 수 없습니다.

1. Android Studio, JDK 21, Android SDK 36을 준비합니다.
2. 비공개 Android 프로젝트를 열고 로컬 SDK 위치를 환경에 맞게 설정합니다.
3. Gradle Wrapper로 의존성을 받아 APK·Lint를 실행합니다.

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:lintDebug
```

설치 가능한 개발 APK는 app/build/outputs/apk/debug/app-debug.apk에 생성됩니다. 기기 연결 시험은 격리된 테스트 환경에서 :app:connectedDebugAndroidTest를 사용합니다.

서버 모바일 화면은 별도 Node 개발 환경에서 관리합니다. 로컬에서 앱 화면 모드만 미리 볼 수 있어도, 네이티브 브리지·OS 권한·실제 FCM 전달까지 검증한 것은 아닙니다.

## 4. APK·AAB·서명

| 항목 | 용도 |
| --- | --- |
| 개발 APK | 기기 설치·내부 기능 검증 |
| release AAB | Google Play에 올리는 App Bundle |
| 업로드키 | Play 업로드 산출물 서명에 사용 |
| Play 앱 서명 | 스토어 배포 앱의 서명 관리, 업로드키와 구분 |
| versionCode | 업데이트 순서 판단용 숫자, 현재 4 |
| applicationId | 스토어에서 앱을 식별하는 패키지, com.arcanagaming.moa |

release Bundle 생성의 기본 Gradle 작업은 아래와 같습니다. 실제 업로드 산출물은 관리 중인 업로드키와 서명 절차를 사용해야 합니다. 이 작업 이름만으로 자동 출시 서명·스토어 제출이 끝나는 것은 아닙니다.

```powershell
.\gradlew.bat :app:bundleRelease
```

현재 0.3.1은 **업로드키로 서명한 AAB를 생성하고 서명·Bundle 구조·패키지·버전·debuggable=false를 확인한 상태**입니다. Bundletool 검증과 APK 변환, 포함된 네이티브 라이브러리의 16KB ELF 정렬도 점검한 기록이 있습니다. Google Play 심사 승인·프로덕션 공개 여부는 별도 확인 대상입니다.

개발 APK와 Play용 AAB의 서명 용도는 다를 수 있습니다. 기존 설치 앱 위에 업데이트할 수 있는지는 패키지·버전뿐 아니라 서명도 영향을 줍니다. 키스토어·비밀번호·인증 개인키와 실제 사용자 데이터를 공개 저장소에 올리지 않습니다.

## 5. 어떤 변경이 새 앱을 필요로 하나?

| 변경 | 반영 방식 |
| --- | --- |
| 게시판 UI·CSS·글쓰기 웹 기능 | 웹 서버 배포, 앱의 새 화면 로드에 반영 |
| 서버 권한·DB·메일·신고 처리 | 서버 코드와 필요한 스키마 갱신 |
| 앱 Java·Manifest·OS 권한·라이브러리 | 새 APK/AAB 빌드와 업데이트 |
| 표시 이름·버전·패키지 관련 설정 | 앱 빌드 필요, 패키지 변경은 기존 앱 식별에 영향 |
| 서버 SMTP·FCM 발송 비밀 설정 | 서버 설정 관리, 앱에 개인키를 포함하지 않음 |

## 6. 확인한 검증 범위

| 구분 | 기록 |
| --- | --- |
| 서버 푸시 자동 시험 | 10개 통과 |
| Android 표시 자동 시험 | 4개 통과 |
| 실제 FCM 전달 | 0.3.0 가상 기기 프로세스 종료 후 4종 수신 |
| 0.3.1 기본 동작 | 이름 '모아', 탐색·설정 유지·뒤로가기·이전 개발 APK 업데이트 서명 |
| Lint | 기존 확인 결과 오류 0건, 경고 9건 |
| release 산출물 | 서명 AAB, Bundle 검증·APK 변환·16KB 네이티브 정렬 점검 |
| 세부 채널 UI | 2026-11-26, 320/390/520px 가로 탐색·이름/별표 묶음 확인 |
| 공개 문서 화면 | 2026-11-27, 격리된 로컬 데모에서 웹·모바일 UI 촬영 |

개별 검증 기록의 버전과 날짜를 구분했습니다. 이번 문서 갱신을 위해 모든 과거 시험을 다시 실행한 것은 아닙니다. 실제 모든 휴대폰·제조사 배터리 정책·네트워크 환경을 검증했다는 뜻도 아닙니다.

## 7. 소스·설정·운영 자료를 나누는 이유

다른 PC에서는 소스를 내려받고 SDK·JDK·Gradle 환경을 맞춰 개발합니다. 운영 DB와 서버 발송 키, 앱 업로드키는 필요한 환경에 별도로 전달합니다. 로컬 SDK 경로·빌드 캐시·키스토어를 프로젝트 공개 설명에 포함하지 않습니다.

앱을 삭제하면 기기의 쿠키와 설정이 사라질 수 있지만 서버 계정이 자동 탈퇴되는 것은 아닙니다. 계정 삭제는 서비스의 회원탈퇴 절차로 처리합니다. 자세한 데이터 처리 안내는 [개인정보처리방침](https://moapark.com/privacy)을 확인하세요.

참고: [Android App Bundle](https://developer.android.com/guide/app-bundle), [앱 서명](https://developer.android.com/studio/publish/app-signing), [WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview).

# Android 푸시 알림의 동작

[앱 소개](../README.md) · [연동·저장 구조](architecture-and-storage.md) · [빌드·검증](development-and-release.md)

## 1. 알림 종류와 제어

| 설정 | 알림 사건 |
| --- | --- |
| 전체 알림 | 이 설치에서 앱 푸시 전체 허용/차단 |
| 글 댓글 | 내 게시글에 다른 회원이 댓글 작성 |
| 대댓글 | 내 댓글에 다른 회원이 답글 작성 |
| 제재 | 제재·해제·신고 처리·게시글 공개 상태 관련 안내 |
| 쪽지 | 다른 회원에게 새 쪽지 수신 |

전체를 꺼도 각 종류 선택은 기억합니다. 다시 켜면 이전 선택을 사용합니다. OS의 앱 전체 권한과 개별 알림 채널 설정도 존중합니다. 앱 설정을 켠 것만으로 Android 시스템에서 차단한 채널이 자동으로 풀리지는 않습니다.

## 2. 최초 권한 선택

Android 13 이상은 POST_NOTIFICATIONS 시스템 권한을 요청합니다. 이전 버전에서는 앱 안내와 시스템 알림 설정을 사용합니다. 사용자가 거절해도 일반 커뮤니티 기능을 이용할 수 있고 나중에 설정에서 알림을 바꿀 수 있습니다.

Firebase Messaging 자동 초기화와 Analytics 수집은 Manifest에서 기본 비활성화합니다. 앱은 로그인·알림 설정·OS 권한 등 조건을 확인해 필요한 FCM 토큰 등록을 진행합니다. Google Analytics SDK를 별도로 추가해 행동 분석을 하는 구성은 아닙니다. 이 설명이 Messaging SDK의 모든 내부 메타데이터 처리가 없다는 뜻은 아닙니다.

## 3. 처음 연결되는 순서

```mermaid
sequenceDiagram
    participant UI as 모바일 화면
    participant Native as PushManager
    participant API as 모아 서버
    participant FCM as Google FCM
    UI->>API: 계정 로그인 · 세션 발급
    UI->>Native: 현재 계정·설정 상태 전달
    Native->>Native: OS 권한·전체 수신 상태 확인
    Native->>API: 공개 Firebase Android 구성 조회
    Native->>FCM: FCM 등록 토큰 확보
    Native->>API: 세션 쿠키 + 기기·토큰·선택·변경 번호
    API->>API: 로그인 회원·기기 인증·순서 검증
    API-->>Native: 등록 상태
```

네트워크를 사용할 수 없으면 WorkManager가 등록 동기화 재시도를 맡습니다. 공개 Firebase 연결 정보와 발송 개인키는 다릅니다. 발송 개인키는 서버에만 두며 앱이 다운로드하지 않습니다.

## 4. 댓글에서 휴대폰까지

```mermaid
sequenceDiagram
    participant Member as 글·쪽지 작성자
    participant API as 모아 API
    participant DB as SQLite
    participant FCM as Google FCM
    participant App as 수신 Android 앱
    Member->>API: 댓글·쪽지 작성 또는 운영 처리
    API->>DB: 원래 데이터 변경
    DB->>DB: 같은 트랜잭션에서 push_queue 기록
    API->>DB: 커밋 후 현재 대상·설정·차단·삭제 확인
    API->>FCM: 데이터 메시지 발송
    FCM->>App: 백그라운드 메시지 전달
    App->>App: 계정·종류·OS 권한·중복 확인
    App->>App: 시스템 알림 표시
```

발송 실패에는 간격을 늘려 재시도하고 유효하지 않은 FCM 토큰은 정리합니다. 1시간이 지난 사건은 발송 대상에서 제외하고 오래된 대기 기록은 2일 기준으로 정리합니다. 실시간 전달을 무조건 보장하는 무한 재시도 구조는 아닙니다.

## 5. 로그아웃·계정 전환

기기 설치를 현재 로그인 회원에 연결합니다. 로그아웃 시 연결을 해제하고, 계정 전환 시 새 회원으로 등록합니다. 변경 번호와 해제 상태를 검사해 오래된 등록 요청이 늦게 도착해도 이전 계정 연결을 복구하지 않게 합니다.

서버 발송 시 대상 상태를 확인하고, 앱 수신 시에도 현재 계정 ID와 메시지 수신 대상을 비교합니다. 같은 이벤트가 다시 도착하면 중복 표시를 막습니다. 서버와 앱 두 곳에서 확인하는 이유는 네트워크 지연·재시도 중 상태가 달라질 수 있기 때문입니다.

## 6. payload와 저장 위치

| 정보 | 위치·역할 |
| --- | --- |
| 실제 글·댓글·쪽지 내용 | 원래 서버 테이블 |
| 기기 등록·FCM 토큰·설정 | push_devices |
| 종류·이벤트·발송 시도·다음 시각 | push_queue |
| 설치 식별·기기 인증값·등록 순서 | 앱 전용 SharedPreferences, 서버에서는 인증값 해시 |
| 현재 계정·종류·이벤트·이동 정보 | FCM 데이터 메시지 |
| 실제 발송용 인증키 | 접근을 제한한 서버 외부 파일 |

쪽지 본문·회원 이메일·징계 자유 입력 사유를 푸시 본문으로 그대로 보내지 않습니다. 알림을 누르면 관련 글이나 프로필의 쪽지함·제재 안내로 이동하고 실제 상세 조회에는 다시 로그인을 확인합니다.

## 7. 앱 종료와 강제 종료

일반적으로 앱 화면을 닫거나 프로세스가 없는 상태에서도 FCM 수신 서비스가 메시지를 처리할 수 있습니다. 그러나 Android 설정에서 **강제 종료**하면 다시 앱을 실행할 때까지 전달이 제한될 수 있습니다. 오프라인·Google Play 서비스·배터리 절약·제조사 정책도 지연 원인입니다.

앱 알림을 끄는 동작과 사이트 알림 기록을 지우는 동작은 다릅니다. 푸시를 받지 않아도 서버의 받은 쪽지·댓글·제재 기록은 해당 화면에서 확인할 수 있습니다.

## 8. 검증 기록

서버 자동 시험은 대상·설정·차단·삭제·로그아웃·재시도 관련 10개, Android 표시 시험은 채널·설정·계정·중복 관련 4개를 통과한 기록입니다. 0.3.0의 별도 가상 기기에서 앱 프로세스 종료 후 카페24 → FCM → Android 시스템 알림으로 4종 실제 수신을 확인했습니다.

![0.3.0 알림 설정과 실제 수신 기록](../assets/push-settings-and-delivery.png)

현재 앱 버전은 0.3.1입니다. 위 결과를 모든 실제 제조사 기기 시험이나 Google Play 승인으로 확대해서 해석하지 않습니다.

참고: [Firebase Cloud Messaging Android 안내](https://firebase.google.com/docs/cloud-messaging/android/get-started), [Android 알림 권한](https://developer.android.com/develop/ui/views/notifications/notification-permission).

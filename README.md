# TCM Push SDK (Android)

## 개요
TCM Push SDK는 Firebase Cloud Messaging(FCM)을 기반으로 Android 앱에서 푸시 수신, 디바이스 등록, 토픽 관리, 리치 푸시(이미지) 등을 쉽게 적용할 수 있도록 제공합니다.

## 요구사항
- Android SDK 23+
- Kotlin/Java (모두 사용 가능)
- Firebase Messaging 설정 완료

## 설치

### 1) 모듈 의존성
멀티 모듈 프로젝트에서 `app`이 `tcm` 모듈을 참조하도록 설정합니다.

```gradle
// app/build.gradle
implementation project(":tcm")
```

AAR로 배포하는 경우에는 AAR 파일을 `app/libs`에 넣고 다음과 같이 참조합니다.

```gradle
// app/build.gradle
debugImplementation(files("libs/tcm-debug.aar"))
releaseImplementation(files("libs/tcm-release.aar"))
```

### 2) Firebase 설정
- `google-services.json`을 앱 모듈에 추가합니다.
- Firebase 콘솔에서 FCM 사용 설정을 완료합니다.

## 빠른 시작

### 1) 초기화
앱 시작 시 `TCM.Builder()`를 사용하여 초기화합니다.

```kotlin
val tcmBuilder = TCM.Builder()

tcmBuilder
    .setPushAgree(true)
    .setDebugEnable(true)
    .setFcmSenderId("YOUR_FCM_SENDER_ID")
    .setCompanyId("YOUR_COMPANY_ID")
    .setCipherKey("YOUR_CIPHER_KEY")
    .setServerUrl("https://your.server.url")
    .setNotificationConfig(
        NotificationConfig.Builder()
            .setExpandable(true)
            .setRing(true)
            .setVibrate(true)
            .setStackable(true)
            .setWakeLockScreen(true)
            .setShowThumbnail(true)
            .setShowThumbnailWhenExpanded(false)
            .setShowLargeIconWhenExpanded(false)
            .create()
    )
    .setBadgeConfig(
        BadgeConfig.Builder()
            .setShowBadge(true)
            .create()
    )

tcmBuilder.build(applicationContext)
```

### 2) 사용자 정보 설정
```kotlin
TCM.getInstance(context).setUserId("userId")
TCM.getInstance(context).setCompanyId("companyId")
```

### 3) 네트워크 로그 설정 (옵션)
```kotlin
TCM.getInstance(context).setNetworkConfig(
    NetworkConfig.Builder()
        .setLogLevel(NetworkLogLevel.DEBUG)
        .create()
)
```

## 푸시 클릭 처리
푸시 클릭 시 데이터 처리를 위해 `NotificationClickActivity`를 구현합니다.

```kotlin
class NotificationClickActivity : NotificationClickAppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val pushData: PushData? = getPushData()
        TCM.getInstance(this).setPushReply(pushData)
    }
}
```

## 리치 푸시(이미지)
푸시 payload에 아래 필드를 포함하면 이미지가 표시됩니다.

- `contentImgurl`: 본문 이미지
- `iconImgurl`: 썸네일 이미지

예시 payload:
```json
{
  "contentImgurl": "https://example.com/image.jpg",
  "iconImgurl": "https://example.com/thumb.jpg"
}
```

## 토픽 관리
```kotlin
// 토픽 목록 조회
TCM.getInstance(context).selectTopic(callback)

// 토픽 등록/해제
TCM.getInstance(context).insertTopic(context, topics)
```

## 주요 클래스
| 클래스 | 설명 |
|---|---|
| `TCM` | SDK 메인 진입점 |
| `NotificationConfig` | 알림 UI/동작 설정 |
| `BadgeConfig` | 뱃지 설정 |
| `PushData` | 푸시 데이터 모델 |
| `NetworkClient` | 네트워크 요청 유틸 |

## Proguard/R8
SDK를 AAR로 배포하는 경우, `consumer-rules.pro`가 포함되어 있어 앱에 자동 적용됩니다.

## 문제 해결
- FCM 토큰이 비어있을 경우: `google-services.json` 설정, Firebase 초기화, 앱 설치 상태를 확인하세요.
- 푸시가 수신되지 않는 경우: 알림 권한 및 디바이스 등록 상태를 확인하세요.

## 라이선스
Copyright (c) 2026 TA9. All rights reserved.

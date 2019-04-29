## SDK 가이드

## native Android SDK 사용 가능 환경
* minSdkVersion : 14 (ice cream sandwich)
* targetSdkVersion : 28 (Oreo)

## SDK 사용을 위한 방화벽 설정
다음 도메인에 대해 양방향 통신이 가능해야 합니다.
* https://policy.acecounter.com
* https://mbr.acecounter.com:10001
* https://dnt.acecounter.com

## 알립니다.
### 1. 구글 안드로이드 Oreo 강제 정책
구글에서는 Android Oreo 사용을 강제 하고 있습니다.
아래의 정책을 참고해주세요.

```
August 2018: New apps required to target API level 26 (Android 8.0) or higher.
November 2018: Updates to existing apps required to target API level 26 or higher.
2019 onwards: Each year the targetSdkVersion requirement will advance.
Within one year following each Android dessert release, new apps and app updates will need to target the corresponding API level or higher.
```

* 출처: [Android developers google blog](https://android-developers.googleblog.com/2017/12/improving-app-security-and-performance.html)

### 2. GCM 서비스 지원 중단으로 FCM 적용 가이드만 제공
 * GCM(Google Cloud Messaging)서비스가 2019년 4월 11일부로 지원 중단 됐습니다.
 * FCM(Firebase cloud messaging)으로의 변경을 권장합니다.

```
As of April 10, 2018, Google has deprecated GCM.
The GCM server and client APIs are deprecated and will be removed as soon as April 11, 2019.
Migrate GCM apps to Firebase Cloud Messaging (FCM), which inherits the reliable and scalable GCM infrastructure, plus many new features.
See the migration guide to learn more.
```

* 출처: [FCM으로 마이그레이션 하기](https://developers.google.com/cloud-messaging/android/android-migrate-fcm)

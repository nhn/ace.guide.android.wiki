## AceCounter Plus Android SDK 가이드 입니다.

* [AceCounter Plus 소개](https://github.com/nhnent/ace.guide.android/wiki/00.AceCounter-Plus-%EC%86%8C%EA%B0%9C)
* [설치 가이드](./01.설치-가이드) 
* [API 가이드](./02.API-가이드) 
* [릴리스 노트](./03.릴리스-노트) 
* [FAQ](./99.FAQ) 

## AceCounter Plus Android SDK 설치 정보
* minSdkVersion : 14
* targetSdkVersion : 26 (Oreo)

| 장치 | 최소 사양  | 권장사양 |
|:--- | :--- | :--- |
| CPU | ARM Cortex-A8 Single (1 Ghz)   | ARM Cortex-A9 Single (1 Ghz) 이상   |
| RAM |256MB LPDDR1 | 512 MB LPDDR1 이상  |
| HDD |2MB 이상 여유 | 2MB 이상 여유

<br>

## SDK 사용을 위한 방화벽 설정
개발 환경에서 아래의 도메인과 포트가 제한이 있으면 SDK 수집이 이루어지지 않아 올바른 설치여부를 파악하기 어렵습니다.  
  
다음 도메인에 대해 양방향 통신이 가능해야 합니다.
* 정책서버 : https://policy.acecounter.com
* 수집서버 : https://mbr.acecounter.com:10001

<br>

## 잠깐! 혹시 알고 계신가요?
### 1. 구글 안드로이드 Oreo 강제 정책
구글에서는 Android Oreo 사용을 강제 하고 있습니다.  
현재 사용자께서는 너무 오래된 앱을 유지보수하고 있지 않으신가요?  
구글 정책 변동에 따라 미리 대비할 필요가 있습니다. 아래의 정책을 참고해주세요.
```
August 2018: New apps required to target API level 26 (Android 8.0) or higher.
November 2018: Updates to existing apps required to target API level 26 or higher.
2019 onwards: Each year the targetSdkVersion requirement will advance. 
Within one year following each Android dessert release, new apps and app updates will need to target the corresponding API level or higher.
```

* 원문 : [Android developers google blog](https://android-developers.googleblog.com/2017/12/improving-app-security-and-performance.html)

### 2. Gcm 서비스 지원 중단 예정
그 동안 많이 사용 해왔던 Gcm(Google Cloud Messaging)서비스가 2019년 4월 11일 부로 지원 중단 됩니다.  
앞으로는 Fcm(Firebase cloud messaging)을 사용해야 합니다.
```
As of April 10, 2018, Google has deprecated GCM. 
The GCM server and client APIs are deprecated and will be removed as soon as April 11, 2019. 
Migrate GCM apps to Firebase Cloud Messaging (FCM), which inherits the reliable and scalable GCM infrastructure, plus many new features. 
See the migration guide to learn more.
```
* 참고 : [FCM으로 마이그레이션 하기](https://developers.google.com/cloud-messaging/android/android-migrate-fcm)


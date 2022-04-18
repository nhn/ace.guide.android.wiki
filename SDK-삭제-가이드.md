에이스카운터 플러스 SDK 삭제 가이드

## aar 파일 삭제
* SDK 설치시 드래그앤드랍 했던 파일을 삭제 합니다.
* lib 폴더 또는 앱 폴더 내부에 존재하는 `AceTM-xxx.aar` 파일을 제거합니다.

![aar](./assets/aar.png)

## 코드 내부에 아래 예시 처럼 AceTM 이름이 포함된 SDK 코드를 모두 제거합니다.

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        AceConfiguration aceConfiguration = new AceConfiguration.Builder(this)
                .setServiceId(this, R.string.acecounter_sid)
                .build();
        AceTM.initialize(aceConfiguration);
    }
}
```
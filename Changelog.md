```
AppSerenity     Admob       AdColony    AppLovin    Chartboost  FacebookAds UnityAds
-----------------------------------------------------------------------------------------
7.1.0           18.3.0      4.1.1       9.10.5      7.5.0       5.6.0       3.4.0
7.0.19          16.0.0      3.3.10      9.7.0       7.3.1       5.0.0       3.1.0       
7.0.18          15.0.0      3.3.5       8.1.3       7.2.0       5.0.0       2.3.0
```


## Version 7.1.0 (Dec 19, 2019)
- FacebookAds: now support Rewarded Video
---
- **Require add `ADMOB APP-ID` to AndroidManifest.xml**
---
- Updated Admob to 18.3.0
- Updated AdColony to 4.1.1
- Updated AppLovin to 9.10.5
- Updated Chartboost to 7.5.0
- Updated FacebookAds to 5.6.0
- Updated UnityAds to 3.4.0
---
- Changed `compileSdkVersion` 26 to 28
- Changed `targetSdkVersion` to 28
- Updated `com.android.tools.build:gradle:3.4.2` (was 3.1.4)
- Updated Gradle to 5.4.1 (was 4.4)
- Updated Google Services to the latest version (available on Dec 19, 2019)
---
If you have a problem with `android.support.#` <vs> `androidx.#` add next lines to `gradle.properties`
```
android.useAndroidX=true
android.enableJetifier=true
```



## Version 7.0.19 (Jun 2, 2019)

- Updated Admob to 16.0.0
- Updated AdColony to 3.3.10
- Updated AppLovin to 9.7.0
- Updated Chartboost to 7.3.1
- Updated UnityAds to 3.1.0


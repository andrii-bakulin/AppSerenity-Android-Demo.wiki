# Add AppSerenitySDK

1. Click File > New > New Module

2. Click `Import .JAR/.AAR Package` then click Next

3. Enter the location of `AppSerenity-7.1.0.aar` file and set `AppSerenitySDK` for Subproject name. Click Finish

4. Add next line to `settings.gradle`
```
include ':AppSerenitySDK'
```

5. Add next lines to `build.gradle`
```
allprojects {
    repositories {
        maven { url "https://adcolony.bintray.com/AdColony" }
    }
}
```

6. Add next lines to `app/build.gradle`
```
...
dependencies {
    ...
    implementation project(':AppSerenitySDK')
    implementation 'com.google.android.gms:play-services-ads:18.3.0'
    implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'

    implementation 'com.adcolony:sdk:4.1.1'
    implementation 'com.applovin:applovin-sdk:9.10.5'
    implementation 'com.facebook.android:audience-network-sdk:5.6.0'
}
```

7. Add to `AndroidManifest.xtml`
```
    <application>
    ..
        <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy" />
    ..
    </application>
```



---


# Initialize AppSerenitySDK

1. Initialization. Best placement to call at Application.onCreate()
```
    @Override
    public void onCreate()
    {
        super.onCreate();

        String AppSerenityAppId  = "10001";
        String AppSerenitySecret = "12345678901234567890123456789012";
        AppSerenity.Orientation AppOrientation = AppSerenity.Orientation.PORTRAIT; // or AppSerenity.Orientation.LANDSCAPE

        // AppSerenity.setDebugLog(true);
        AppSerenity.setAppIdAndSecret( this, AppSerenityAppId, AppSerenitySecret, AppOrientation );
    }
```

2. Add activity lifecycle methods:
```
    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        AppSerenity.onCreate(this);
    }

    @Override
    public void onResume()
    {
        super.onResume();
        AppSerenity.onResume(this);
    }

    @Override
    public void onPause()
    {
        super.onPause();
        AppSerenity.onPause(this);
    }

    @Override
    public void onDestroy()
    {
        super.onDestroy();
        AppSerenity.onDestroy(this);
    }
```

# Next Steps
- [Banners](banners)
- [Interstitial Ads](interstitial)
- [Rewarded Video Ads](rewarded-video)
- [Additional Methods](additional-methods)

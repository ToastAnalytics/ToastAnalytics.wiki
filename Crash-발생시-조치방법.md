## AndroidManifest.xml에 appstore meta-data가 누락된 경우

    Caused by: java.lang.NullPointerException
        at com.toast.android.analytics.common.utils.ManifestUtil.getMetaValue(ManifestUtil.java:37)
        at com.toast.android.analytics.common.config.Settings.readManifest(Settings.java:238)
        at com.toast.android.analytics.common.config.Settings.initialize(Settings.java:211)
        at com.toast.android.analytics.common.Analytics.initializeSdk(Analytics.java:100)
        at com.toast.android.analytics.GameAnalytics.initializeSdk(GameAnalytics.java:221)
        at com.xxxxxxxx.sample.MainActivity.onCreate(MainActivity.java:18)
        at android.app.Activity.performCreate(Activity.java:5275)
        at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1087)
        at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2167)

**해결방법** - Androidmanifest.xml에 아래 meta-tag를 추가합니다.

    <!-- store meta data -->
    <meta-data 
        android:name="com.toast.android.analytics.appstore"
        android:value="Google"/>

--

## Google Player Service library를 추가해야 하는 경우

    java.lang.NoClassDefFoundError: com.google.android.gms.common.GooglePlayServicesUtil
        at com.toast.android.analytics.common.Analytics.initializeSdk(Analytics.java:131)
        at com.toast.android.analytics.GameAnalytics.initializeSdk(GameAnalytics.java:221)
        at com.xxxxxxxx.sample.MainActivity.onCreate(MainActivity.java:18)
        at android.app.Activity.performCreate(Activity.java:5275)
        at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1087)
        at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2167)
        at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2253)
        at android.app.ActivityThread.access$800(ActivityThread.java:142)
        at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1203)
        at android.os.Handler.dispatchMessage(Handler.java:102)
        at android.os.Looper.loop(Looper.java:136)
        at android.app.ActivityThread.main(ActivityThread.java:5120)
        at java.lang.reflect.Method.invokeNative(Native Method)
        at java.lang.reflect.Method.invoke(Method.java:515)
        at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:792)
        at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:608)
        at dalvik.system.NativeStart.main(Native Method)

--

## AndroidManifest.xml에 google play serivce version을 추가해야 합니다

    Caused by: java.lang.IllegalStateException: The meta-data tag in your app's AndroidManifest.xml does not have the right value.  Expected 6171000 but found 0.  You must have the following declaration within the <application> element:     <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
        at com.google.android.gms.common.GooglePlayServicesUtil.E(Unknown Source)
        at com.google.android.gms.common.GooglePlayServicesUtil.isGooglePlayServicesAvailable(Unknown Source)
        at com.toast.android.analytics.common.Analytics.initializeSdk(Analytics.java:131)
        at com.toast.android.analytics.GameAnalytics.initializeSdk(GameAnalytics.java:221)
        at com.xxxxxxxx.sample.MainActivity.onCreate(MainActivity.java:18)
        at android.app.Activity.performCreate(Activity.java:5275)
        at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1087)
        at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2167)
        ... 11 more

**해결방법** - Androidmanifest.xml에 아래 meta-tag를 추가합니다.

    <!-- google play service version -->
    <meta-data 
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
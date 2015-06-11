## Unity로 제작된 Android게임에서 Campaign 노출 후 버튼이 클릭되지 않는 경우 조치방법
* 유사이슈<br/>
http://stackoverflow.com/questions/14469045/unity3d-android-java-plugin-button-added-on-unityplayer-activity-touch-not
http://answers.unity3d.com/questions/385786/java-plugin-button-added-on-unityplayeractivity-to.html?sort=oldest
* 해결방법<br/>
`<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />` <br>
http://forum.unity3d.com/threads/forward-native-events-to-dalvik.227958/
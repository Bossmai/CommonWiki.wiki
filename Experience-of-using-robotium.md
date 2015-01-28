1. When create new "android test project" in Eclipse, select test target to "this project", the creation step has flaw makes project.properties missing (not all the time). once such issue occurs, just simply add a empty text file under the project and rename to project.properties will work.

2. tools to download: android_sdk, eclipse, java, de-compile tools like aapt.exe, apktool.jar, dex2jar

3.SET JAVA_HOME, ANDROID_HOME, add path to 
**%ANDROID_HOME%\tools;**
**%ANDROID_HOME%\platform-tools;**
**%JAVA_HOME%\bin;**
**%ANDROID_HOME%\build-tools\21.1.2\;**

4. simply resign jar file with below code (save as bat file)
**jarsigner -keystore %ANDROID_HOME%\\.android\debug.keystore -storepass android -keypass android %1 androiddebugkey**
**zipalign 4 %1 temp.apk**
**del %1**
**ren temp.apk %1**

Tip: for jdk version upper thatn 7, using

jarsigner -sigalg MD5withRSA -digestalg SHA1 -keystore %ANDROID_HOME%\\.android\debug.keystore -storepass android -keypass android %1 androiddebugkey 


5.sample xml for AndroidManifest.xml

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="your.test.project.package"
    android:versionCode="1000"
    android:versionName="1.0" >

    <uses-sdk android:minSdkVersion="17" />

    <instrumentation
        android:name="android.test.InstrumentationTestRunner"
       ** android:targetPackage="the.package.name.of.test.target.apk"** />
    
     <application
        android:icon="@drawable/ic_launcher">
        <uses-library android:name="android.test.runner" />
    </application>
</manifest>

target package name could be found using ddms or decomplie the apk

6. required jar file robotium-solo-XXX.jar, currently I am using version 4.0

7. code sample from my Test1.java (ifeng.news testing case), some tips below:
//the test class need a constructor with the class of testing target project's main activity. in my case it's **Class.forName("com.ifeng.news2.activity.SplashActivity");**
//solo is the key entry for the whole interaction with app 
this.solo = new Solo(getInstrumentation(), getActivity());

//easy way to wait for things done 
**solo.waitForActivity(solo.getCurrentActivity().toString());**

ABOUT INSTALL AND RUN
install apk using adb install target.apk
some failure case:
file system read only - adb remount rw
XXX downgrade, - version too old compare to the existing one
file already exist - 2 apk with same package name and different signature, to install success , remove the previous one from the simulator
failed with process crash, restart simulator

run unit test using command line: adb shell am instrument -w test.package.name/android.test.InstrumentationTestRunner
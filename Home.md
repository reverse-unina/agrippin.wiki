# AGRippin

AGrippin is a toolset for test case generation for Android applications that incorporates a Search-Based Testing Technique.

# Prerequisites

## Software

* Windows 7 or Windows 8
* JDK v.1.7.0.170 or greater
* Android Developer Tool v22.3.0-887826
* Android 2.3.3 libraries (Android SDK Manager)
* Ant 1.9.3 or greater

## Environment Variables

Tali operazioni consistono nel settaggio di alcune variabili d’ambiente:

    ANDROID_HOME deve essere settata come path di Android sdk (es: C:\Android\android-sdk)
    JAVA_HOME deve essere settata come path di Java jdk (es: C:\Java\jdk1.7.0_170)

La variabile d’ambiente PATH deve contenere i seguenti percorsi:
- cartella bin di ant (es: C:\apache-ant-1.9.3\bin)
- cartella bin di Java jdk (es: C:\Java\jdk1.7.0_25\bin)
- cartella dell’sdk contenente emulator.exe (es: C:\Android\android-sdk/tools)
- cartella dell’sdk contenente adb.exe (es: C:\Android\android-sdk\platform-tools)
- cartella dell’sdk contenente il file aapt.exe. (es C:\Android\android-sdk\buildtools\17.0.0);
Un esempio completo è:
 ANDROID_HOME="C:\Android\android-sdk"
 JAVA_HOME="C:\Java\jdk1.7.0_25"
 PATH="%PATH%;C:\Android\android-sdk/platform-tools;C:\Android\androidsdk\tools;C:\Android\android-sdk\buildtools\17.0.0;C:\Ant\bin;C:\Java\jdk1.7.0_2

5\bin”.
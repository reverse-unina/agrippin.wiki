# AGRippin

AGrippin is a toolset for test cases generation for Android applications that incorporates a Search-Based Testing Technique.

# Prerequisites

## Software

* Windows 7 or Windows 8
* JDK v.1.7.0.170 or greater
* Android Developer Tool v22.3.0-887826
* Android 2.3.3 libraries (Android SDK Manager)
* Ant 1.9.3 or greater

## Environment Variables

To run AGRippin, you have to set the following environment variables:

    ANDROID_HOME deve essere settata come path di Android sdk (C:\Android\android-sdk)
    JAVA_HOME deve essere settata come path di Java jdk (C:\Java\jdk1.7.0_170)

Furthermore, you have to add the following paths to the PATH environment variable:

* ant "bin" directory (C:\apache-ant-1.9.3\bin)
* jdk "bin" directory (C:\Java\jdk1.7.0_25\bin)
* android sdk subdirectory containing the file "emulator.exe" (C:\Android\android-sdk\tools)
* android sdk subdirectory containing the file "adb.exe" (C:\Android\android-sdk\platform-tools)
* android sdk subdirectory containing the file "aapt.exe" (C:\Android\android-sdk\buildtools\17.0.0)

As an example:

    ANDROID_HOME="C:\Android\android-sdk"
    JAVA_HOME="C:\Java\jdk1.7.0_25"
    PATH="%PATH%;C:\Android\android-sdk/platform-tools;C:\Android\androidsdk\tools;C:\Android\android-sdk\buildtools\17.0.0;C:\Ant\bin;C:\Java\jdk1.7.0_25\bin”

## Installing the Telnet Client

# Preliminary Operations

## Creation of the Android Virtual Device (AVD)

## Creation of the Test Project

# Toolset Configuration

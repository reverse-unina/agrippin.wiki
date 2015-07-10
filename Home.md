# AGRippin

AGrippin is a toolset for test cases generation for Android applications that incorporates a Search-Based Testing Technique.

# Prerequisites

## Software

* Windows 7 or Windows 8
* ADT Bundle Windows 20130219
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

The Telnet Client featured by Windows 7 (or 8) is not installed by default. This utility is needed in order to save the state of the Android Virtual Device (AVD). To install this tool:

1. Open "Control Panel"
2. Choose "Programs and Features"
3. Click on "Turn Windows features on or off"
4. Check the Checkbox near to "Telnet Client"
5. Click on the "OK" button

# Preliminary Operations

## Creation of the Android Virtual Device (AVD)

AndroidRipper must be executed on an Android Virtual Device (AVD). 
The AVD can be created by exploiting the AVD Manager tool provided by the Android SDK.

![AVD Configuration](https://github.com/reverse-unina/agrippin/blob/master/docs/images/avd-configuration.PNG)

The AVD must be configured whit the following parameters:

* **Target:** Android 2.3.3 - API Level 10 (or newer)
* **Device Ram Size** 512MB (or more)
* **Max VM Heap:** 128 MB
* **Internal Storage:** 200 MB (or more)
* **SD Card Size:** 64 MB (or more)
* **Snapshot:** Enabled

> **Warning:** it is strongly recommended to create a new AVD for any Ripping execution.

## Creation of the Test Project

> **Note:** the Application Under Testing (AUT) should already be in your Workspace.

Before executin AGRippin you have to create an "Android Test Project" using Eclipse ADT Bundle. For this purpose download [this zip file](https://github.com/reverse-unina/agrippin/blob/master/test_template.zip).

Using the "Import Wizard" of the Eclipse IDE import this project in your Workspace.

![Eclipse Import](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-001.png)
![Eclipse Import](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-002.png)

The imported project should look like this:

![Imported Project](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-003.png)

Create a new "Android Test Project" for your AUT in the Workspace. During the wizard, select "Android 2.3.3" as your "Build Target".

![Android Test Project](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-004.png)
![Android Test Project](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-005.png)
![Android Test Project](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-006.png)

Copy and Overwrite the following directories in the newely created Android Test Project from the Template Project: "ripper_src", "droid_models", "src", "libs".

![Copy and Overwrite](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-007.png)

The Android Test Project now should look like this:

![Copy and Overwrite](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-008.png)

> **Warning:** please check that the "ripper_src" and "droid_models" directories are correctly seen as "Source Folders". It is strongly recommended to copy the directories one directory at a time.

Open the AndroidManifest.xml from the Android Test Project and change the "Package" to "it.unina.androidripper".

![Package](https://github.com/reverse-unina/agrippin/blob/master/docs/images/new-test-project-009.png)

# Toolset Configuration

The AGRippin Toolset can be configured to vary the parameters influencing the technique execution. To change the configuration of the Toolset you should edit the "config.properties" file. Follows a brief description of each parameter in the file.

* **Appname:** Name of the AUT
* **Exp_dir:** Path of the directory that will contain the results of the experiment.
* **testPath:**
* **avdName:**
* **appPath:**
* **appPackage:**
* **mainClass:**
* **testSuitePath:**
* **testClass:**
* **avd_folder:**
* **sdkPath:**
* **ex_dir:**
* **nIterations:**
* **turnover:**
* **parentSub:**
* **crossover:**
* **dim_min:**
* **grownFactor:**
* **iteq:**
* **npulse:**
* **optimize:**
* **navigation:**
* **Debug:**
* **Seed:**

# Output

In the directory configured in the parameter "Exp_dir" the Toolset puts the outputs of the experiments.

* The directories featuring a name starting with "coverage" contain the Emma coverage files (*.em); each directory is realted to a single iteration.
* The directory "files" contains: the different "GUI States" identified during the experiment in the file "activities.xml"; the XML files featuring a name starting with "guitree" contain "GUI Tree Model" at each iteration;the JAVA files featuring a name starting with "AndroidGuiTest" contain the jUnit test cases run at each iteration.
* The directories featuring a name starting with "output" contain the coverage reports generated by Emma in HTML format for each iteration.
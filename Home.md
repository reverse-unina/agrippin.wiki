# AGRippin

AGrippin is a toolset for test cases generation for Android applications that incorporates a Search-Based Testing Technique.

# Prerequisites

## Software

* Windows 7 or Windows 8
* ADT Bundle Windows ([Win32](http://dl.google.com/android/adt/adt-bundle-windows-x86-20140702.zip), [Win64](http://dl.google.com/android/adt/adt-bundle-windows-x86_64-20140702.zip))
* JDK v.1.7.0.170 or greater
* Android Developer Tool v22.3.0-887826
* Android 2.3.3 libraries (Android SDK Manager)
* Ant 1.9.3 or greater

## Environment Variables

To run AGRippin, you have to set the following environment variables:

* ANDROID_HOME, the path to the directory containing the Android SDK
* JAVA_HOME, the path to the directory containing the JDK

Furthermore, you have to add the following paths to the PATH environment variable:

* ant "bin" directory
* jdk "bin" directory
* android sdk subdirectory containing the file "emulator.exe"
* android sdk subdirectory containing the file "adb.exe"
* android sdk subdirectory containing the file "aapt.exe"

As an example:

    ANDROID_HOME="C:\Android\android-sdk"
    JAVA_HOME="C:\Java\jdk1.7.0_25"
    PATH="%PATH%;C:\Android\android-sdk/platform-tools;C:\Android\android-sdk\tools;C:\Android\android-sdk\buildtools\17.0.0;C:\Ant\bin;C:\Java\jdk1.7.0_25\bin”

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

Before executin AGRippin you have to create an "Android Test Project" using Eclipse ADT Bundle. For this purpose download [this zip file](https://github.com/reverse-unina/agrippin/blob/master/test_template.zip?raw=true).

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

# Running AGRippin

To run AGRippin you should download [this zip file](https://github.com/reverse-unina/agrippin/blob/master/agrippin.zip?raw=true).

## Toolset Configuration

The AGRippin Toolset can be configured to vary the parameters influencing the technique execution. To change the configuration of the Toolset you should edit the "config.properties" file. Follows a brief description of each parameter in the file.

* **Appname:** Name of the AUT
* **Exp_dir:** Path of the directory that will contain the results of the experiment.
* **testPath:** Path of the directory containing the source code of the Android Test Project previously created
* **avdName:** Name of the AVD previously created
* **appPath:** Path of the AUT source code
* **appPackage:** Main Package of the AUT
* **mainClass:** Main Activity of the AUT
* **testSuitePath:** Path of the directory that will contain the TestSuites generated during the process
* **testClass:** The name of the Test Suites generated during the process (default = AndroidGuiTest)
* **avd_folder:** Path of the directory ".android" containing the Android AVDs
* **sdkPath:** Path of the Android SDK
* **ex_dir:** Path of the batch files of the Toolset
* **nIterations:** Maximum number of iterations
* **turnover:** Turnover Percentage
* **parentSub:** (abbr. Parent Substitution) "yes" or "no"; if this parameter is set to "yes", the chromosome (i.e. test case) to be replaced will be a "parent", otherwise the chromosome with the lowest fitness will be replaced
* **crossover:** Crossover Percentage
* **mutationList:** List Input Mutation Percentage
* **mutation:** Input Mutation Percentage
* **dim_min:** minimal dimension of the Test Suite
* **grownFactor:** Growth Factor
* **iteq:** The maximum number of consecutive iterations that the toolset should wait before hypotizing the reaching of a Local Maximum. When this event occurs the toolset will change the turnover percentage for an iteration.
* **npulse:** The maximum tournover percentage changes before stopping the alghorithm.
* **optimize:** "yes" or "no"; if the value is set to "yes" the Test Suite resulting from the process will be furtherly optimized.
* **navigation:** "yes" or "no"; if this parameter is set to "yes" the starting the suite will be generated automatically before beginning the process; if you have previously generated a Test Suite in the path configured in "Exp_dir" you should set this parameter to "no"
* **Debug:** "yes" or "no"; if the parameter is set to "no" the "random seed" will be generated by the SDK, otherwise the "random seed" can be set manually
* **Seed:** the "random seed" (used only if Debug=yes)

As an example, we report a sample configuration file:

    appname = Trolly
    ripperStrategy = Systematic
    exp_dir = C:\\experimentation\\output
    testPath = C:\\experimentation\\TrollyTest\\src\\it\\unina\\androidripper
    avdName = test
    appPath = C:\\experimentation\\Trolly
    appPackage = caldwell.ben.trolly
    mainClass = caldwell.ben.trolly.Trolly
    testSuitePath = C:\\experimentation\\TrollyTest
    testClass = AndroidGuiTest
    avd_folder = C:/Users/Testing/.android
    sdkPath = C:\\Android\\android-sdk
    ex_dir = C:\\experimentation\\agrippin\\batch
    nIterations = 30
    turnover = 0.15
    parentSub = no
    crossover = 0.70
    mutationList = 0.15
    mutation = 0.15
    dim_min = 50
    grownFactor = 2.0
    iteq = 3
    npulse = 30
    optimize = yes
    navigation = yes
    debug = yes
    seed = 0

## Launch AGRippin

To run AGRippin you should launch the script:

    genetic_test_launcher.bat

## Output

In the directory configured in the parameter "Exp_dir" the Toolset puts the outputs of the experiments.

* The directories featuring a name starting with "coverage" contain the Emma coverage files (*.em); each directory is realted to a single iteration.
* The directory "files" contains: the different "GUI States" identified during the experiment in the file "activities.xml"; the XML files featuring a name starting with "guitree" contain "GUI Tree Model" at each iteration;the JAVA files featuring a name starting with "AndroidGuiTest" contain the jUnit test cases run at each iteration.
* The directories featuring a name starting with "output" contain the coverage reports generated by Emma in HTML format for each iteration.
> [!CAUTION]
> <b>These instructions are valid only for [Karate 1.5.2](https://github.com/karatelabs/karate/tree/v1/karate-robot).</b>
> The Windows desktop support is [not part of v2](https://github.com/karatelabs/karate/blob/main/docs/MIGRATION_GUIDE.md#desktop-automation-karate-robot).
> <br/> Please [contact us](https://karatelabs.io/contact-us) if you have an enterprise or support requirement

This is a guide for setting up [Karate Robot](https://karatelabs.github.io/karate/karate-robot) with Visual Studio Code on a Windows machine.

## Install Visual Studio Code and official Karate extension
Download it from [https://code.visualstudio.com/](https://code.visualstudio.com).

Follow the [instructions here](https://github.com/karatelabs/vscode-extension) to install the official Karate extension for VS Code and make sure you can run a simple API test.

If you don't use Maven or Gradle, you will need to manually add the Karate libraries (`*.jar` files) to the runtime / classpath as we will see in the section below.

## Download Karate Standalone JAR
Look for the [latest release](https://github.com/karatelabs/karate/releases) on GitHub and scroll down to find the "Assets". Look for the file with the name: `karate-<version>.jar`. Download it to the root of your project folder. Renaming the file to `karate-robot.jar` is optional.

## Download Karate Robot
Look for the [latest release](https://github.com/karatelabs/karate/releases) on GitHub and scroll down to find the "Assets". Look for the file with the name: `karate-robot-<version>.jar`. Download it to the root of your project folder. Renaming the file to `karate-robot.jar` is optional.

> If you want to use specific versions of Karate, refer: [Using Specific Versions of Karate](#using-specific-versions-of-karate).

Your project should look something like this:

<img height="250" alt="image" src="https://github.com/user-attachments/assets/9054aed1-e292-4147-a809-f3d89c034b58" />

## Edit Karate Extension Settings

Click on the extensions icon on the left, and then click on the "gear" icon for the Karate extension, and choose "Extension Settings" as shown below:

<img height="600" src="https://github.com/karatelabs/karate/assets/915480/cda93c1a-2b26-4bf8-a0bb-bfabf5f88d0e">

<p>&nbsp;</p>

Find the settings for "Run: Mode" and change it to `standalone`.

<img height="180" alt="image" src="https://github.com/user-attachments/assets/4cad0ee8-b66d-468e-8c96-caa0ead30a4f" />

<p>&nbsp;</p>

Find the setting for "Run: Mode Jars" and change it to `.` (which means the project folder).

<img height="180" alt="image" src="https://github.com/user-attachments/assets/76a45661-b5a1-4217-9f6f-3f31db64bafa">

Now you are ready to run Karate Robot tests.

Create a new feature file called `calc.feature` with the following contents:

```cucumber
Feature: windows calculator

Scenario:
* robot { window: 'Calculator', fork: 'calc', highlight: true, highlightDuration: 500 }
* click('Clear')
* click('1')
* click('Add')
* click('2')
* click('Equals')
* match locate('//text{3}').name == '3'
* screenshot()
```

Click on the `Run >>` "CodeLens" to run the test. You should see something like this, and the Windows calculator application should appear and be tested.

<img width="700" src="https://github.com/karatelabs/karate/assets/915480/6fa463b4-8de0-46df-b91a-5ff519651d28">

Click on the link in the log to see the HTML report and it should contain a screenshot of the last step.

<img width="700" src="https://github.com/karatelabs/karate/assets/915480/47072db5-8a0f-43a4-ae32-86360eeee491">

### Different Calculator Version
Depending on the version of Windows that you are on, the calculator behaves differently, so use this version of the `calc.feature` if needed:

```cucumber
Feature: windows calculator

Scenario:
* robot { window: 'Calculator', fork: 'calc', highlight: true, highlightDuration: 500 }
* click('Clear')
* click('One')
* click('Plus')
* click('Two')
* click('Equals')
* match locate('#CalculatorResults').name == 'Display is 3'
* screenshot()
* click('Close Calculator')
```

### Debug Mode
This is a must for writing and maintaining tests and one of the best things about the IDE support. This requires you to [purchase a Pro subscription](https://github.com/karatelabs/karate-vscode-extension#pro-upgrade).

Now try "Karate Debug" again, but this time before you do anything, set a break-point, see the red-dot on line 12 below.

<img width="500" src="https://user-images.githubusercontent.com/915480/83354119-a94ab200-a374-11ea-8dac-e1e59455e8ff.png"/>

And as we expect, Karate will stop at the break-point like seen below.

<img width="800" src="https://user-images.githubusercontent.com/915480/83354153-e020c800-a374-11ea-86eb-11bb5d28061c.png"/>

Now you can do some interesting things. Find the "Debug Console" tab in the bottom pane (click on the "..." icon if needed) and type `highlightAll('//button')`

<img width="500" src="https://user-images.githubusercontent.com/915480/83354299-663d0e80-a375-11ea-99e6-6c1f1cee8acf.png"/>

Hit ENTER and you should see this. You can try other commands such as `highlight('6')`. Any Karate step should work. You can see how this is extremely useful for building or troubleshooting tests.

<img width="400" src="https://user-images.githubusercontent.com/915480/83354329-9e445180-a375-11ea-83d2-d9ac42782ba6.png"/>

Note that you can even [step *back* and edit & hot-reload steps](https://twitter.com/KarateDSL/status/1252817691963830272). Also see [this video](https://twitter.com/ptrthomas/status/1265334089407541249).

### Pre-Step Hook
This is needed when using Karate-Robot for desktop automation and when you use the Karate extension in debug mode. Most of the time, Karate-Robot expects a particular application-window to be "in focus" and visible, and on top of all other windows. But when you use the debug actions such as [step-forward], [continue] etc. after hitting a break-point - the Visual Studio Code window would be the one having "focus" instead.

So there needs to be a way to tell Karate to "flip" focus back to the AUT (Application Under Test). This can be easily done - as Karate has a way to execute any arbitrary script *before* resuming execution when in debug mode. And typically, the most effective way is to trigger an `ALT+TAB` [input](https://github.com/intuit/karate/tree/develop/karate-robot#input) sequence.

The Visual Studio Code Launch Configuration (`.vscode/launch.json`) for the [Karate Debug Server](https://github.com/intuit/karate/wiki/Debug-Server) takes an optional `debugPreStep` parameter. You can create a launch configuration by clicking on the "Run and Debug" icon and selecting the option to create a `launch.json` file as shown below:

<img height="400" src="https://github.com/karatelabs/karate/assets/915480/d46c108a-ccac-4186-8727-4245ad1b09f7"/>

Select "Karate" as the debugger and you will get a `launch.json` file created. You will need to add the `debugPreStep` entry.

For example, this is the configuration that can switch focus to the previously most recently focused window:

```json
        {
            "type": "karate",
            "name": "default",
            "request": "launch",
            "feature": "${file}",
            "debugPreStep": "input(Key.ALT + Key.TAB)"
        }
```

Note that the step-prefix (e.g. `*`, `Given`, `When` then etc. can be omitted). Only a single step can be configured, but the good thing is that you can [`call`](https://github.com/intuit/karate#call) any valid feature if you have a need to run a sequence of pre-step operations:

```
    "debugPreStep": "call read('some.feature')"
```

### Windows Tips
The "[Inspect.exe](https://docs.microsoft.com/en-us/windows/win32/winauto/inspect-objects)" tool can be used to figure out how to select UI elements. One way to acquire this is to install the [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/) (selecting "Windows SDK for Desktop C++ x86" should be sufficient).

It seems that there may be better options such as [Accessibility Insights for Windows](https://accessibilityinsights.io/docs/en/windows/overview) so you could try that - or any other similar tool instead.

## Tesseract Data Files
Besides [image-driven navigation](https://github.com/intuit/karate/tree/develop/karate-robot#image-locators), Karate Robot has experimental support for OCR (Optical Character Recognition) that can be useful in case there is no other way you could find to "select" an element or control, possibly because it is a UI framework that Windows has limited support for.

For the OCR support to work, you need to separately download some data files. You can [read the documentation for details](https://github.com/intuit/karate/tree/develop/karate-robot#ocr-locators), but for now we will just use the defaults for "English" and just add a single data-file in a pre-defined (default) directory.

* Download [`eng.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/raw/master/eng.traineddata) from the [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) data-set.

* Place this in a `tessdata` folder in the root of your Karate project folder. This is how it should look.

<img width="500" src="https://user-images.githubusercontent.com/915480/83354733-317e8680-a378-11ea-9cb4-e75f8b4b9f65.png"/>

Now you can enter this command in the Debug Console (when a debug / breakpoint session is in progress) and hit ENTER.

```
robot.active.debugExtract()
```

<img src="https://user-images.githubusercontent.com/915480/83354772-79051280-a378-11ea-836e-937aabef7f37.png" width="500"/>

You should see Karate attempt to OCR-scan the "active" window for text:

<img width="500" src="https://user-images.githubusercontent.com/915480/83354992-2298d380-a37a-11ea-858a-6902ba99a6dc.png"/>

For convenience an additional Window will appear with details so that you can study it at leisure.

<img width="500" src="https://user-images.githubusercontent.com/915480/83355103-c1253480-a37a-11ea-9128-2c28bdba6e4c.png"/>

### Please Contribute !
There may be some more work needed to make the OCR capabilities more accurate and robust, please do contribute if you can !

## Command Line
To run tests on the command-line, you have to install a Java runtime and the karate binaries manually, so follow [these instructions](https://karatelabs.github.io/karate/karate-netty/#standalone-jar).

## Using Specific Versions of Karate

For convenience, the Karate VS Code extension, bundles and embeds the latest version of Karate. Teams maintaining large test-suites using advanced features may want to "lock-down" the version of Karate used, which is important when collaborating within a team and running tests in Continuous Integration.

To use a specific version of Karate (and Karate Robot) with Visual Studio code, follow the [instructions here](https://github.com/karatelabs/karate-vscode-extension/wiki/Run-Mode:-Custom).

## Karate Robot Documentation
Note that when using an RC release, the latest documentation would be in the `develop` branch:

[https://github.com/intuit/karate/tree/develop/karate-robot](https://github.com/intuit/karate/tree/develop/karate-robot)

## Mac Support
Karate Robot can work even on a Mac or be used for general-purpose desktop automation. Try this script:

```cucumber
Feature: browser + robot test

Scenario:
# make sure chrome is running
# * karate.exec('Chrome')
# on windows you may need to change this to "New Tab"
* robot { window: '^Chrome', highlight: true, highlightDuration: 500 }
# on windows use Key.CONTROL
* input(Key.META + 't')
* input('karate dsl' + Key.ENTER)
```
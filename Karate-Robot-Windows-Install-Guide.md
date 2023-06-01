To make this a comprehensive guide, this will take you through the process of installing [Karate Robot](https://github.com/karatelabs/karate/tree/master/karate-robot) on a freshly provisioned Windows box from [AWS](https://aws.amazon.com/windows). You may be able to skip some of the steps (e.g. installing Java) depending on what already exists in your environment.

## Acquire Windows Instance
The AMI chosen is "Microsoft Windows Server 2022".

## Install Visual Studio Code and official Karate extension
Download it from [https://code.visualstudio.com/](https://code.visualstudio.com).

Follow the [instructions here](https://github.com/karatelabs/karate/wiki/Get-Started:-Visual-Studio-Code) to install the official Karate extension for VS Code and make sure you can run a simple API test.

The good thing about the official Karate extension for VS Code is that it includes the Karate runtime. You will need to manually add `karate-robot.jar` to the runtime as we will see in the section below.

## Download Karate Robot
Look for the [latest release](https://github.com/karatelabs/karate/releases) on GitHub and scroll down to find the "Assets". Look for the file with the name: `karate-robot-<version>.jar`. Download it to the root of your project folder, and rename the file to `karate-robot.jar`.

Your project should look something like this:

<img height="400" src="https://github.com/karatelabs/karate/assets/915480/550ff1c5-374d-4a63-ad68-738e561e1be5">

## Edit Karate Extension Classpath

Click on the extensions icon on the left, and then click on the "gear" icon for the Karate extension, and choose "Extension Settings" as shown below:

<img height="600" src="https://github.com/karatelabs/karate/assets/915480/cda93c1a-2b26-4bf8-a0bb-bfabf5f88d0e">

Find the setting for "Classpath Prefix" and change it to `.,./karate-robot.jar`

<img height="300" src="https://github.com/karatelabs/karate/assets/915480/a4e53645-2cb1-4d44-aaa5-9e556b76e6e3">

```
karate src/demo/robot/calc.feature
```

Or if it is the "old" version of the Windows Calculator, use this:

```
karate src/demo/robot/calc-old.feature
```

Here's what the "old" calculator test in action looks like:

<img width="800" src="https://user-images.githubusercontent.com/915480/83353046-689b6a80-a36d-11ea-9883-085a3591c073.png"/>

So at this point you can create and run Karate tests for Windows applications ! But to really get productive, we recommend that you use the Visual Studio Code IDE support.



### Install the Karate Runner

After installing, open Visual Studio Code and go to "Extensions" (the bottom vertical tab on the left). You can type "karate" in the search-box to find the [Karate Runner](https://marketplace.visualstudio.com/items?itemName=kirkslota.karate-runner) extension.

<img width="400" src="https://user-images.githubusercontent.com/915480/83353145-1d358c00-a36e-11ea-9b1d-22c9c8d268ba.png"/>

### Change Command Line Settings

Click on "Install". After that you should see the "gear" icon, click on it to edit some extra settings needed for Karate Robot. Choose the "Extension Settings" option from the menu.

<img width="550" alt="image" src="https://user-images.githubusercontent.com/915480/83353369-cfba1e80-a36f-11ea-976f-dc6fdab9c040.png"/>

Scroll down to find this setting called "Command Line Args"

<img width="400" src="https://user-images.githubusercontent.com/915480/83353431-33444c00-a370-11ea-9472-2c53c877f8a3.png"/>

Change it to add `karate-robot.jar`. The whole line would be:

```
java -cp karate.jar;karate-robot.jar;. com.intuit.karate.Main
```

<img width="400" src="https://user-images.githubusercontent.com/915480/83353491-8b7b4e00-a370-11ea-808a-d385c0f57df3.png"/>

Now the IDE is ready to open Karate projects and files and run and even debug tests. Go to `File --> Open Folder` and browse to the Karate / project folder.

Here we have also opened the `calc.feature` (or `calc-old.feature`).

<img width="800" src="https://user-images.githubusercontent.com/915480/83353542-f75db680-a370-11ea-9316-4fdca9765876.png"/>

Note how you can click on `Karate Run` at the top of the file to run a test. You can try it now, but you will get this error.

<img width="600" src="https://user-images.githubusercontent.com/915480/83353616-60ddc500-a371-11ea-9b08-b60df03cb0a2.png"/>

### Change Default Shell

This is because Visual Studio Code uses "powershell" by default instead of "cmd.exe" which is what we need. There is an easy way to set this. Click on the "Task" drop-down you see in the bottom "Terminal" tab and you should see an option to "Select Default Shell" like you see above.

> If you really need to use PowerShell, you can try by modifying the [Command Line Settings](#change-command-line-settings) to have the `-cp` (classpath) argument within single-quotes: e.g. `java -cp 'karate.jar:karate-robot.jar;.' com.intuit.karate.Main`

And now you can choose `cmd.exe`.

<img width="600" src="https://user-images.githubusercontent.com/915480/83353667-c2059880-a371-11ea-8b84-a19df8b0b4d9.png"/>

You can change this any time by going to File --> Preferences --> Settings and searching for "terminal windows". For more information on changing the default terminal on Windows, refer to [this thread on Stack Overflow](https://stackoverflow.com/q/42729130/143475).

<img width="400" src="https://user-images.githubusercontent.com/915480/83353721-304a5b00-a372-11ea-9558-479110995fce.png"/>

Now try clicking again on "Karate Run" in the `Feature:` and it should work. Note that you can see reports in the `target/surefire-reports` folder - which even includes screenshots if requested as part of the test-script.

<img width="800" src="https://user-images.githubusercontent.com/915480/83353950-a4d1c980-a373-11ea-80de-07993522376e.png" width="700"/>

### Debug Mode
This is a must for writing and maintaining tests and one of the best things about the IDE support. Try clicking on "Karate Debug". This one-time prompt to select a "Debug Configuration" will come up. You can choose `Karate (debug)`.

<img width="400" src="https://user-images.githubusercontent.com/915480/83353992-fed28f00-a373-11ea-932d-c18fac97de45.png"/>

You don't have to change the default "Launch Configuration" that will be created. You can close this `launch.json` tab now and get back to the feature file.

<img width="800" src="https://user-images.githubusercontent.com/915480/83354043-448f5780-a374-11ea-957f-c4f9ecfdb8c0.png"/>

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
This is needed when using Karate-Robot for desktop automation and when you use the Karate-Runner in debug mode. Most of the time, Karate-Robot expects a particular application-window to be "in focus" and visible, and on top of all other windows. But when you use the debug actions such as [step-forward], [continue] etc. after hitting a break-point - the Visual Studio Code window would be the one having "focus" instead.

So there needs to be a way to tell Karate to "flip" focus back to the AUT (Application Under Test). This can be easily done - as Karate has a way to execute any arbitrary script *before* resuming execution when in debug mode. And typically, the most effective way is to trigger an `ALT+TAB` [input](https://github.com/intuit/karate/tree/develop/karate-robot#input) sequence.

The Visual Studio Code Launch Configuration (`.vscode/launch.json`) for the [Karate Debug Server](https://github.com/intuit/karate/wiki/Debug-Server) takes an optional `debugPreStep` parameter. For example, this is the configuration that can switch focus to the previously most recently focused window:

```json
{
  "type": "karate",
  "name": "Karate (debug): Standalone",
  "request": "launch",
  "feature": "${command:karateRunner.getDebugFile}",
  "karateOptions": "",
  "karateCli": "${config:karateRunner.karateJar.commandLineArgs} -d",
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

## Karate Robot Documentation
Note that when using an RC release, the latest documentation would be in the `develop` branch:

[https://github.com/intuit/karate/tree/develop/karate-robot](https://github.com/intuit/karate/tree/develop/karate-robot)
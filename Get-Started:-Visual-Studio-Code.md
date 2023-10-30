## Video

A 4 minute video walk-through of these steps (installing Visual Studio Code, the official Karate extension, and running your first API test) can be viewed here: [Karate Kick Start - From Zero to First API Test in VS Code](https://youtu.be/1fjHqRQgQL8)

## Install Visual Studio Code

First, you will need [Visual Studio Code](https://code.visualstudio.com/) installed. Open it before going to the next step.

> Note that there is an even easier way to run your first Karate test using [GitHub Codespaces](https://github.com/karatelabs/karate/wiki/Get-Started:-GitHub-Codespaces), and you don't need to install anything.

## Install Extension
The official VS Code Extension from Karate Labs can be found here: [Karate](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate). To easily install it from within VS Code, click on the "Plugins" icon in the activity-bar and search for "karate".

Make sure you choose the one from Karate Labs as shown below. It will have a verified "blue tick" and the logo is in the shape of a circle.

<img height="350" src="https://user-images.githubusercontent.com/915480/223573153-5de670a5-06bd-404a-8b38-4ba9869804c1.png"/>

## Sign In

You will be able to view and edit files, but for running tests, you need at least a PLUS subscription.

How to sign in and the differences between PLUS and PRO are explained here: [Sign In](https://github.com/karatelabs/karate-vscode-extension/tree/main#how-to-sign-in)

## Create Project Folder
Open a new project and create a folder if required. This is where you can place your Karate tests. Tests are in files with a `*.feature` extension. Here below, we created a project folder called `karate-demo` and we are now creating a file called `httpbin.feature`.

<img height="200" alt="image" src="https://user-images.githubusercontent.com/915480/223573918-dbe3ac0e-fd6f-41ff-9bd2-3c04dfc0dec2.png">

## Create First API Call

Cut and paste the following text into the new file you created. This is a simple HTTP `POST` call to a URL at `https://httpbin.org`.

```cucumber
Feature:

Scenario:
  * url 'https://jsonplaceholder.typicode.com'
  * path 'users'
  * method get
```
<img height="250" alt="image" src="https://user-images.githubusercontent.com/915480/223574435-44c209f2-994c-4566-a342-c46d295f47f7.png">

## Run Karate Script

Now click on the `Run` "codelens" to run the test:

<img height="250" alt="image" src="https://user-images.githubusercontent.com/915480/223574843-fad8b020-8e0c-4e96-94a6-37ddb9737cef.png">

## View HTML Report

The "Output" tab should be visible with the log of all the HTTP calls and test results. Click on the link as shown below to open the HTML report.

<img height="400" alt="image" src="https://user-images.githubusercontent.com/915480/223575089-58a0fff7-e3d5-4a49-b1eb-4d659d728edf.png">

## Add an Assertion

Assertions are the *most* important part of any test and especially API tests ! Karate makes validating JSON payloads super easy.

Add the following 2 lines to the test script, you can cut-and-paste from the text below. This is an easy to read check if the HTTP status code in the response is `200` and whether the JSON returned in the API response contains the data expected.

```cucumber
  * status 200
  * match response[0] contains { id: 1, name: 'Leanne Graham', website: 'hildegard.org' }
```

<img height="350" alt="image" src="https://user-images.githubusercontent.com/915480/223575590-0698c9fb-9e61-47ab-a613-03a704c3eb2f.png">

## Get an Assertion to Fail

You can re-run the test and make sure the assertions pass. Change the `200` or the `myValue` to see what happens if an assertion fails. Refresh the HTML report in the browser to see what a failure looks like in the HTML report.

## Do More

You can now refer to the [documentation](https://github.com/karatelabs/karate#setting-and-using-variables) and [examples](https://github.com/karatelabs/karate-examples/blob/main/README.md) for more complex tests !

## Ask Questions

The best place to ask questions on how to use Karate or if you get stuck is the [Karate "tag" on Stack Overflow](https://stackoverflow.com/questions/tagged/karate).
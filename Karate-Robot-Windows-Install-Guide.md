To make this a comprehensive guide, this will take you through the process of installing [Karate Robot](https://github.com/intuit/karate/tree/develop/karate-robot) on a freshly provisioned Windows box from [AWS](https://aws.amazon.com/windows).

The main pre-requisites are
* a 64-bit Windows OS
* a 64-bit Java Runtime
* the Karate binaries
  * karate.jar
  * karate-robot.jar
* Visual Studio Code
  * with the Karate Runner plugin
* Tesseract Data Files (optional)

## Acquire Windows Instance
It has to be 64-bit. After we created one on AWS, we installed [FireFox](https://www.mozilla.org/en-US/firefox/new/) because the stock Internet Explorer makes it hard to download files.

<img src="https://user-images.githubusercontent.com/915480/83351731-2883ba00-a364-11ea-9800-54f87480bff2.png" width="700"/>

## Install Java Runtime
Before you do this, check if you already have Java installed by opening a `cmd` terminal and typing:

```
java -version
```

If it responds with a version that is 1.8.0_112 or greater (Java version 8) and less than Java 12, you are all set !

Here, clearly Java is not present:

<img src="https://user-images.githubusercontent.com/915480/83351826-ed35bb00-a364-11ea-8a76-c9c1d2ad6d71.png"/>


Go to [https://www.java.com/download](https://www.java.com/download) in a browser and you should see something like this. Java 8 is preferred, so you can download this.

<img src="https://user-images.githubusercontent.com/915480/83351887-764cf200-a365-11ea-8257-e135d7c48349.png" width="800"/>

Download the EXE, run it and go through the install process.

Open a fresh `cmd` terminal Window and test that Java is installed.

<img src="https://user-images.githubusercontent.com/915480/83351993-10ad3580-a366-11ea-994e-e3000a995945.png"/>

## IntelliJ
Karate has an official IntelliJ plugin: https://plugins.jetbrains.com/plugin/19232-karate

This is the best option (auto-complete, syntax, run-configurations, embedded JSON / XML and debug), so choose this if possible.

If you use IntelliJ IDEA, embedded JavaScript support will also be available.

## Eclipse
* install the free Cucumber-Eclipse plugin from https://cucumber.io/cucumber-eclipse/
* then you will be able to right-click within any `*.feature` file and [Run As -> Cucumber Feature]
* Refer to the Cucumber-Eclipse wiki for more: http://bit.ly/2mDaXeV
* If you see warnings such as `Step 'xxx' does not have a matching glue code` or `required(..)+ loop did not match anything at input Scenario:` - refer to [this ticket](https://github.com/intuit/karate/issues/90)

## Visual Studio Code
You can choose to install just syntax support such as [this one](https://marketplace.visualstudio.com/items?itemName=stevejpurves.cucumber).

### VS Code Karate Plugin
The [Karate Plugin](https://marketplace.visualstudio.com/items?itemName=kirkslota.karate-runner) created by Kirk Slota supports the [stand alone JAR executable](https://github.com/intuit/karate/tree/master/karate-netty#standalone-jar) ([see video](https://twitter.com/KarateDSL/status/1149828960101924864)). It also works with standard Maven projects (or Gradle projects with some tweaks) and you can switch between other Java IDE-s if you want.

The best part about this plugin is a "native" step-through and debug experience ([see video](https://twitter.com/KarateDSL/status/1167533484560142336)). You can even step *back* during a session, re-play steps and *even* edit and hot-reload code at the same time !

If you run into issues, you can find additional instructions here: [Karate Robot Windows Install Guide](https://github.com/intuit/karate/wiki/Karate-Robot-Windows-Install-Guide#install-visual-studio-code) - and note that a common source of problems is due to Powershell being the "Default Shell" for VS Code. [Switch to `cmd` instead](https://github.com/intuit/karate/wiki/Karate-Robot-Windows-Install-Guide#change-default-shell) to avoid problems.

To get the best experience after installing [Visual Studio Code](https://code.visualstudio.com) we suggest the following extension if you use Java + Maven. To configure, go to the `View Menu` -> `Extensions`.

* [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)

# Other Useful Links

[Getting started with just the (free) IntelliJ Community Edition](https://youtu.be/W-af7Cd8cMc) using the [Maven quick-start](https://github.com/karatelabs/karate#quickstart).

[Soumendra Daas](https://twitter.com/sdaas) has created a nice example and guide that you can use as a reference here: [`hello-karate`](https://github.com/Sdaas/hello-karate). This demonstrates a Java Maven + JUnit4 project set up to test a [Spring Boot](http://projects.spring.io/spring-boot/) app.

Another blog post which is a good step-by-step reference is [this one by Micha Kops](https://semaphoreci.com/community/tutorials/testing-a-java-spring-boot-rest-api-with-karate) - especially if you use the 'default' maven folder structure instead of the [one recommended](https://github.com/intuit/karate#folder-structure) in the Karate documentation.

And one more up-to-date and useful reference is this [step-by-step guide by Andy Knight](https://automationpanda.com/2018/12/10/testing-web-services-with-karate/) using Visual Studio Code instead of Eclipse or IntelliJ.
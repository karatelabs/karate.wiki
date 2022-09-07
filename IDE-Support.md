## Visual Studio Code

### VS Code Karate Plugin
The official [Karate Plugin](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate) supports a step-through and debug experience.

## IntelliJ
Karate has an official IntelliJ plugin: https://plugins.jetbrains.com/plugin/19232-karate

This is the best option (auto-complete, syntax, run-configurations, embedded JSON / XML and debug), so choose this if possible.

If you use IntelliJ IDEA, embedded JavaScript support will also be available.

## Eclipse
* install the free Cucumber-Eclipse plugin from https://cucumber.io/cucumber-eclipse/
* then you will be able to right-click within any `*.feature` file and [Run As -> Cucumber Feature]
* Refer to the Cucumber-Eclipse wiki for more: http://bit.ly/2mDaXeV
* If you see warnings such as `Step 'xxx' does not have a matching glue code` or `required(..)+ loop did not match anything at input Scenario:` - refer to [this ticket](https://github.com/intuit/karate/issues/90)


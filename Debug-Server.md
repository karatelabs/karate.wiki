Karate has first-class debug support based on the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) (DAP) standard. The Karate Labs Pro IDE plugins take care of starting a debug session automatically and passing the details of feature files and break-points to the debug server.

# karate-debugserver

⚠️  This extra dependency is needed in Karate 1.4.1 onwards. Debugging is supported only in the Pro version of the Karate Labs IDE plugins for [IntelliJ](https://plugins.jetbrains.com/plugin/19232-karate) and [VS Code](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate).

The [karate-debugserver](https://central.sonatype.com/artifact/io.karatelabs/karate-debugserver) artifact is available via Maven or Gradle.

All approaches documented here require this extra dependency on the classpath. Here is the snippet you need for Maven:

```xml
        <dependency>
            <groupId>io.karatelabs</groupId>
            <artifactId>karate-debugserver</artifactId>
            <version>{karate.debugserver.version}</version>
            <scope>test</scope>
        </dependency>
```

# IntelliJ
With the above extra dependency in place for a Maven or Gradle project, you can debug a Karate test if you are on the Karate Labs Pro version of the [IntelliJ plugin](https://plugins.jetbrains.com/plugin/19232-karate).

# VS Code
Using the debug server in VS Code depends on how you are using Karate.

## VS Code Bundled
If using the [bundled](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate#run-mode) Karate runtime in the Pro version of the Karate Labs extension, debugging of feature files should work without any extra setup.

## VS Code and Standalone JAR
If you are using a version of Karate that is 1.4.1 or greater, you should add the [karate-debugserver](#karate-debugserver) JAR to the [custom classpath](https://github.com/karatelabs/karate-vscode-extension/wiki/Run-Mode:-Custom). You can download the latest JAR from [here](https://central.sonatype.com/artifact/io.karatelabs/karate-debugserver/versions).

## VS Code and Maven
If you are on the Karate Labs Pro version of the [VS Code extension](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate) switching the "Run Mode" to Maven should be sufficient to be able to debug a Karate feature file from the `Debug` codelens.

## VS Code and Gradle
If using VS Code and [Gradle](https://github.com/intuit/karate/wiki/Gradle), you can define a task to do this:

```gradle
task karateDebug(type: JavaExec) {
    classpath = sourceSets.test.runtimeClasspath
    main = 'com.intuit.karate.Main'
}
```

And then you can use the ["Run Mode Custom"](https://github.com/karatelabs/karate-vscode-extension/wiki/Run-Mode:-Custom) to hook up debugging from VS Code.

# Karate CLI Options
For a full list, refer to the [documentation](https://github.com/intuit/karate/tree/master/karate-netty#standalone-jar) or use the `-h` or `--help` option.

* `-t` tags
* `-T` threads
* `-n` `Scenario` name
* feature-file or path (directory) as the last parameter
* you can append a line-number (e.g: `:30`) to the feature-file above if you want to only execute that `Scenario` (or `Scenario Outline` row in an `Examples` table.

What this means is you can debug parallel-execution if you want - which may be useful to troubleshoot problems in large test-suites. VS Code extension users can create an additional [launch configuration](https://github.com/karatelabs/karate-vscode-extension#launch-configurations) and instead of using the `feature` key, add a new one called `karateOptions` - where you can add the details of the tags, threads and feature / paths to execute as the `feature` property.

```json
        {
            "type": "karate",
            "name": "myname",
            "request": "launch",
            "feature": "${file}",
            "karateOptions": "-t ~@ignore -T 5"
        }
```
Karate has first-class debug support based on the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) (DAP) standard. The Karate Labs Pro IDE plugins take care of starting a debug session automatically and passing the details of feature files and break-points to the debug server.

# karate-debugserver

⚠️  This extra dependency is optional - but required for IDE debugging support in Karate 1.4.1 onwards. Debugging is supported only in the Pro version of the Karate Labs IDE plugins for [IntelliJ](https://plugins.jetbrains.com/plugin/19232-karate) and [VS Code](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate).

The [karate-debugserver](https://central.sonatype.com/artifact/io.karatelabs/karate-debugserver) artifact is available via Maven or Gradle.

All runtime approaches documented below (except "VS Code Bundled") require this extra dependency on the classpath.

Here is the snippet you need for Maven:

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
Using the debug server in VS Code depends on how you are using Karate. Choose from the 4 options below.

## VS Code Bundled
If using the [bundled](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate#run-mode) Karate runtime in the Pro version of the Karate Labs extension, debugging of feature files should work without any extra setup.

## VS Code and Standalone JAR
If you are using a version of Karate that is 1.4.1 or greater, you should add the [karate-debugserver](#karate-debugserver) JAR to the [custom classpath](https://github.com/karatelabs/karate-vscode-extension/wiki/Run-Mode:-Custom). You can download the latest JAR from [here](https://central.sonatype.com/artifact/io.karatelabs/karate-debugserver/versions).

## VS Code and Maven
If you are on the Karate Labs Pro version of the [VS Code extension](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate) switching the "Run Mode" to Maven should be sufficient to be able to debug a Karate feature file from the `Debug` codelens. You will need to add the [karate-debugserver](#karate-debugserver) dependency to your `pom.xml`.

## VS Code and Gradle
If using VS Code and [Gradle](https://github.com/intuit/karate/wiki/Gradle), you will need to add the [karate-debugserver](#karate-debugserver) dependency to your `build.gradle`. Then, you can define a task to do this in your `build.gradle`:

```gradle
task karate(type: JavaExec) {
    classpath = sourceSets.test.runtimeClasspath
    main = 'com.intuit.karate.Main'
}
```

This sets up things so that `gradle karate --args=-d` on the command-line will start a debug session. In VS Code, use the ["Run Mode Custom"](https://github.com/karatelabs/karate-vscode-extension/wiki/Run-Mode:-Custom) to start debugging from VS Code. 
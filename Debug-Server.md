Karate has first-class debug support based on the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) (DAP) standard. The Karate Labs Pro IDE plugins take care of starting a debug session automatically and passing the details of feature files and break-points to the debug server.

## karate-debugserver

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

## Maven
When using Karate as a Java library (typically via Maven or Gradle), you can directly use the main class `com.intuit.karate.Main` via Maven like this:

```
mvn test-compile exec:java -Dexec.mainClass=com.intuit.karate.Main -Dexec.args=-d -Dexec.classpathScope=test
```

## Gradle
If using [Gradle](https://github.com/intuit/karate/wiki/Gradle), you can define a task to do this:

```gradle
task karateDebug(type: JavaExec) {
    classpath = sourceSets.test.runtimeClasspath
    main = 'com.intuit.karate.Main'
}
```

And with that, on the command-line you can do this:

```
gradle karate --args="-d" 
```

## Karate Options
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
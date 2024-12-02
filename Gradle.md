Here is a simple `build.gradle` for Karate and JUnit 5. Please also refer to the [main README](https://github.com/intuit/karate#gradle).

Make sure you change the `karateVersion` from `X.X.X` to the version you need, the latest one will be visible [here](https://github.com/karatelabs/karate/releases). 

```gradle
plugins {
    id 'java'
}

ext {
    karateVersion = 'X.X.X'
}

dependencies {
    testImplementation "io.karatelabs:karate-junit5:${karateVersion}"
}

sourceSets {
    test {
        resources {
            srcDir file('src/test/java')
            exclude '**/*.java'
        }
    }
}

test {
    useJUnitPlatform()
    systemProperty "karate.options", System.properties.getProperty("karate.options")
    systemProperty "karate.env", System.properties.getProperty("karate.env")
    outputs.upToDateWhen { false }
}

repositories {
    mavenCentral()
}
```

# Gatling
It is possible to use the [Karate Gatling integration](https://github.com/intuit/karate/tree/master/karate-gatling) with Karate by using a custom `JavaExec` task. Refer to the [documentation here](https://github.com/intuit/karate/tree/master/karate-gatling#gradle).

Also the [karate-todo](https://github.com/karatelabs/karate-todo) example has a sample `build.gradle` on the [wiki](https://github.com/karatelabs/karate-todo/wiki/Gradle).
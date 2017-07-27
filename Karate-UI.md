# Introduction
Karate includes a UI in the 'karate-core' JAR itself from version [0.5.0](https://github.com/intuit/karate/releases/tag/0.5.0) onwards. While experimental right now, it should mature rapidly with feedback (and hopefully code pull-requests) so that it becomes an integral part of the test dev experience.

Here is a preview of what it can do: [Video](https://twitter.com/ptrthomas/status/889356965461217281)

## Java API
While you can choose a file from the 'File' menu, things are designed so that you can 'script' it to open the feature file you are working on, and save significant time - not needing to fiddle with browsing around and selecting files via the UI.

```java
import com.intuit.karate.ui.App;
import org.junit.Test;

public class CatsUiRunner {
    
    @Test
    public void testApp() {
        App.run("src/test/java/demo/cats/cats.feature", "dev");
    }    
    
}
```

So just running the above 'as a JUnit test' would load the specified feature file with the `karate.env` set to `dev`.

You can also do this to just bring up the UI after which you can use the File-->Open menu to manually choose a file.

```java
App.main(new String[]{});
```

The advantage of doing this from within your project is that in case you are using Java interop or depending on any JAR-s in the maven classpath (dependencies) - Karate would work correctly even while running in "UI" mode.

## Postman Import
This is experimental, but can load most Postman collections. Use the Import-->Open menu for this.

In the current 0.5.0 version the Karate *.feature file is also created on the file system next to the original Postman collection file. You can also view the "raw" form of the script from the UI and cut and paste it.
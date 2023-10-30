## Video

An 8 minute video walk-through of these steps (installing IntelliJ, Git, the official Karate plugin, a JDK, and running your first API test) can be viewed here: [Karate Kick Start - From Zero to First API Test in IntelliJ IDEA](https://youtu.be/OwnIIoouWDo)

## Install IntelliJ

The official Karate plugins work for both IntelliJ IDEA and the Community Edition. They can be downloaded from here: [https://www.jetbrains.com/idea/download](https://www.jetbrains.com/idea/download)

## Install Plugin

The Karate official plugin can be found on the JetBrains Market place here: [Karate](https://plugins.jetbrains.com/plugin/19232-karate). It will be easier to install from within the IDE, read on below.

From within the IDE, go to the `Settings` dialog (typically accessible via `File -> Settings -> Plugins`) and select `Plugins` on the left. Type `karate` into the search field (for the `Marketplace`) as shown below.

<img width="1171" alt="image" src="https://user-images.githubusercontent.com/915480/231367398-5e5a9c9f-4905-422c-887c-21778019fa94.png">

<div><br/></div>

Click on the `Install` button. After the install you may be asked to restart IntelliJ.

## Sign In

You will be able to view and edit files, but for running tests, you need at least a PLUS subscription.

How to sign in and the differences between PLUS and PRO are explained here: [Subscribe](https://github.com/karatelabs/karate-intellij-plugin/wiki/Subscribe)

## Open a Project

When you open IntelliJ you should see a dialog where you can create a `New Project` like this (when `Projects` is selected on the left).

![image](https://user-images.githubusercontent.com/915480/231375858-fd228b3d-b90e-4dc0-b02a-9b25d8ea6ece.png)

### Using the Maven Archetype
You can use the Karate Maven archetype to create a simple starter project. Or you can go to the next section which is a bit simpler: [Cloning the Karate Template](#cloning-the-karate-template)

After you click `New Project` you can choose `Maven Archetype` as the "Generator" on the left. 

For "Catalog" choose `Maven Central`. Then type `com.intuit.karate:karate-archetype` into the `Archetype` field.

You should see something like this below. Here we are using Karate version 1.4.0 - but you can use the [latest version](https://github.com/karatelabs/karate#quickstart) as per the documentation.

<img width="938" alt="image" src="https://user-images.githubusercontent.com/915480/231372378-7cdf9c5d-ae17-4e91-a1ee-d696ab615d1d.png">

Now click the `Create` button and once done, you should have a valid Karate Maven / Java project ready. Here below, we have opened the sample `users.feature`.

<img width="1025" alt="image" src="https://user-images.githubusercontent.com/915480/231373110-5b2c8310-79b3-40c2-aa50-894760e14378.png">

### Cloning the Karate Template

Instead of using the Maven Archetype, you can choose the `Get From VCS` option after you [open IntelliJ](#open-a-project) and type in the Git URL as shown below. Also refer to the [Kick Start YouTube video](https://youtu.be/OwnIIoouWDo) that shows this step for the IntelliJ Community Edition. If Git is not installed, IntelliJ can do it for you, which is very convenient.

<img width="762" alt="image" src="https://user-images.githubusercontent.com/915480/231377758-127c83dd-02ec-4860-97b9-cec09e0cfe0f.png">

### Other Ways to Create a Project
* If you have Maven installed, you can follow [these instructions](https://github.com/karatelabs/karate/wiki/Get-Started:-Maven-and-Gradle) and then open the project in IntelliJ.
* If you have Git installed, you can clone this [karate-template](https://github.com/karatelabs/karate-template) project or the sample [karate-test](https://github.com/ptrthomas/karate-test) project.

## Run A Test

Click on the `>>` icon in the code-editor (on the same line where `Feature:` appears) and you will see an option to `Run` the file.

<img width="771" alt="image" src="https://user-images.githubusercontent.com/915480/231373427-ca6fc61c-93ed-4fba-b011-8d03e05431b1.png">

## View Reports

After running a test, you will see the test results window in your IDE. If you scroll all the way down on the console (button highlighted in red), you will see a link to open the HTML report.

![image](https://user-images.githubusercontent.com/915480/231374763-542724cd-7cb3-40f3-8b44-da60bd1cbbc7.png)

## Do More

You can now refer to the [documentation](https://github.com/karatelabs/karate#setting-and-using-variables) and [examples](https://github.com/karatelabs/karate-examples/blob/main/README.md) for more complex tests !

## Ask Questions

The best place to ask questions on how to use Karate or if you get stuck is the [Karate "tag" on Stack Overflow](https://stackoverflow.com/questions/tagged/karate).

The official Karate plugins work for both IntelliJ IDEA and the Community Edition. They can be downloaded from here: [https://www.jetbrains.com/idea/download](https://www.jetbrains.com/idea/download)

## Install Plugin

From within the IDE, go to the `Settings` dialog (typically accessible via `File -> Settings -> Plugins`) and select `Plugins` on the left. Type `karate` into the search field (for the `Marketplace`) as shown below.

<img width="1171" alt="image" src="https://user-images.githubusercontent.com/915480/231367398-5e5a9c9f-4905-422c-887c-21778019fa94.png">

Click on the `Install` button. After the install you may be asked to restart IntelliJ.

## Open a Project

### Using the Maven Archetype
If you are new to Karate, you can use the Karate Maven archetype to create a simple starter project. When you click `New Project` from within IntelliJ, you can choose `Maven Archetype` as the "Generator" on the left. 

For "Catalog" choose `Maven Central`. You should see something like this below. Here we are using Karate version 1.4.0 - but you can use the [latest version](https://github.com/karatelabs/karate#quickstart) as per the documentation.

<img width="938" alt="image" src="https://user-images.githubusercontent.com/915480/231372378-7cdf9c5d-ae17-4e91-a1ee-d696ab615d1d.png">

Now click the `Create` button and once done, you should have a valid Karate Maven / Java project ready. Here below, we have opened the sample `users.feature`.

<img width="1025" alt="image" src="https://user-images.githubusercontent.com/915480/231373110-5b2c8310-79b3-40c2-aa50-894760e14378.png">

## Run A Test

Click on the `>>` icon in the code-editor (on the same line where `Feature:` appears) and you will see an option to `Run` the file.

<img width="771" alt="image" src="https://user-images.githubusercontent.com/915480/231373427-ca6fc61c-93ed-4fba-b011-8d03e05431b1.png">

## View Reports

After running a test, you will see the test results window in your IDE. If you scroll all the way down on the console (button highlighted in red), you will see a link to open the HTML report.

![image](https://user-images.githubusercontent.com/915480/231374763-542724cd-7cb3-40f3-8b44-da60bd1cbbc7.png)

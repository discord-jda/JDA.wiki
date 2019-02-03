# IntelliJ IDEA Setup

1. Open the Project view
2. Create a new Project

    ![project](https://i.imgur.com/webTCoy.png)
3. Select `Gradle` > `Java`
4. Configure your SDK to use Java 1.8

    ![gradle](https://i.imgur.com/qpdkFph.png)
5. Click `Next` and fill in your groupId and your artifactId. Example: `me.name` and `bot`

    ![artifact](https://i.imgur.com/wK89v0C.png)
6. Check `Use auto-import` and click `Next` > `Finish`

    ![settings](https://i.imgur.com/ANSIjtw.png)
7. Let intellij index your project.
8. Open `build.gradle`
9. Populate the build file with the following
    ```gradle
    plugins {
        id'application'
        id'com.github.johnrengelman.shadow' version '4.0.4'
    }
    
    mainClassName = 'com.example.jda.Bot'
    
    version '1.0'
    def jdaVersion = '3.8.2_459'
    
    sourceCompatibility = targetCompatibility = 1.8
    
    repositories {
        jcenter()
        // Required for OkHTTP 3.13.0-SNAPSHOT
        maven { url 'https://oss.sonatype.org/content/repositories/snapshots/' }
    }
    
    dependencies {
        compile "net.dv8tion:JDA:$jdaVersion"
    }
    
    compileJava.options.encoding = 'UTF-8'
    ```
> Note: Replace the `jdaVersion` with the one mentioned [here](https://github.com/DV8FromTheWorld/JDA/releases/latest)<br>
> Replace the `mainClassName` value with the path to your main class later on! 

10. Setup a source folder as `src/main/java`
11. Create your group package. Example: `me.name.bot`
12. Make your main class. Example: `Bot.java`
13. Configure the `mainClassName` value in the `build.gradle` to your class. Example: `me.name.bot.Bot`

![final](https://i.imgur.com/sTeHgZc.png)

>Note: You have to use `JDABuilder.addEventListener(new Bot())` for events to work

14. To build your finished project simply use the `shadowJar` task in your gradle tool window on right hand side of your editor.
    > You can also run your project with the `run` gradle task!
15. Continue with [[Getting Started|3)-Getting-Started]]
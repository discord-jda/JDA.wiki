## How to start developing with Netbeans
[![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg?version=3.0.0_165) ](https://bintray.com/dv8fromtheworld/maven/JDA/3.0.0_165/link)

To start developing with Netbeans, follow one of the guides below:
* [Jar Setup](#jar-setup)
* [Gradle Setup](#gradle-setup)
* [Maven Setup](#maven-setup)

### Jar Setup

1. **Download the latest (binary) version of JDA (with dependencies), as well as the javadocs**<br>
http://home.dv8tion.net:8080/job/JDA/<br>
![Downloads](http://i.imgur.com/fNN4vOf.png)

2. **Make a new Java Application**<br>
![JavaApp](http://i.imgur.com/9mOkwmA.png)

3. **Add the jar as a dependency**<br>
Right-click the "Libraries" folder in your project, and select "Add JAR/Folder..."<br>
![Jar](http://i.imgur.com/5CZIJYF.png)<br>
Find the JDA...withDependencies.jar and add it.<br>
Right-click on the newly-added Jar file, and select "Edit..."<br>
![Edit](http://i.imgur.com/Jvt8574.png)<br>
Select "Browse..." and add the javadoc jar<br>
![Browse](http://i.imgur.com/bm51esA.png)

4. **Start developing!**

### Gradle Setup

(coming soon)

### Maven Setup

1. **Make a new Maven Java Application**<br>
![MavenApp](http://i.imgur.com/smGUSi6.png)

2. **Open up the pom.xml in the Project Files**<br>
![Pom](http://i.imgur.com/f58Dbjy.png)

3. **Add JCenter as a repository**<br>
    ```xml
        <repositories>
            <repository>
                <id>central</id>
                <name>bintray</name>
                <url>http://jcenter.bintray.com</url>
            </repository>
        </repositories>
    ```

4. **Add JDA as a dependency**<br>
    ```xml
        <dependencies>
            <dependency>
                <groupId>net.dv8tion</groupId>
                <artifactId>JDA</artifactId>
                <version>LATEST</version>
            </dependency>
        </dependencies>
    ```
>Note: Use the latest version, which can be found at the top of this page.<br>

>Note: These can go anywhere within the `<project></project>` tags. Your final POM might look like this: https://hastebin.com/zidalejahu.xml

5. **Start developing!**
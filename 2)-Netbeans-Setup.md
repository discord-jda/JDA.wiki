## How to start developing with Netbeans
[ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)

To start developing with Netbeans, follow one of the guides below:
* [Jar Setup](#jar-setup)
* [Gradle Setup](#gradle-setup)
* [Maven Setup](#maven-setup)

### Jar Setup

1. **Download the latest (binary) version of JDA (with dependencies), as well as the javadocs**<br>
    https://ci.dv8tion.net/job/JDA/
    <br>![Downloads](http://i.imgur.com/fNN4vOf.png)
2. **Make a new Java Application**
    
    ![JavaApp](http://i.imgur.com/9mOkwmA.png)
3. **Right-click the `Libraries` folder in your project, and select `Add JAR/Folder...`**
    
    ![Jar](http://i.imgur.com/5CZIJYF.png)<br>
4. **Find the `JDA...withDependencies.jar` and add it.**
5. **Right-click on the newly-added Jar file, and select `Edit...`**
    
    ![Edit](http://i.imgur.com/Jvt8574.png)
6. **Select `Browse...` and add the javadoc jar**
    
    ![Browse](http://i.imgur.com/bm51esA.png)
7. **Start developing!**

### Gradle Setup

(coming soon)

### Maven Setup

1. **Make a new Maven Java Application**
    
    ![MavenApp](https://i.imgur.com/smGUSi6.png)
2. **Open up the pom.xml in the Project Files**
    
    ![Pom](https://i.imgur.com/f58Dbjy.png)
3. **Add JCenter as a repository**
    ```xml
    <repositories>
        <repository>
            <id>central</id>
            <name>bintray</name>
            <url>http://jcenter.bintray.com</url>
        </repository>
        <repository> <!-- Required for OkHTTP 3.13.0-SNAPSHOT -->
            <id>sonatype</id>
            <name>sonatype-snapshots</name>
            <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        </repository>
    </repositories>
    ```

4. **Add JDA as a dependency**
    ```xml
    <dependencies>
        <dependency>
            <groupId>net.dv8tion</groupId>
            <artifactId>JDA</artifactId>
            <version>VERSION</version>
        </dependency>
    </dependencies>
    ```
>Note: Use the latest version, which can be found at the top of this page.<br>
>Note: These can go anywhere within the `<project></project>` tags.

5. **Start developing!**
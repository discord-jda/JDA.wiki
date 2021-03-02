## How to start developing with Eclipse

[ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)

To start developing with Eclipse, follow one of the guides below:

- [[Gradle Setup|2)-Eclipse-Setup#gradle-setup]] (recommended)
- [[Maven Setup|2)-Eclipse-Setup#maven-setup]]
- [[Jar Setup|2)-Eclipse-Setup#jar-setup]]

> Help rewrite this page, send a direct message to Minn#6688 for further information

***
#### Gradle Setup

1. If you have *Eclipse IDE for Java Developers* installed, skip to **2.**, otherwise you need to install the *Buildship Gradle Integration plugin* first:
  - Open up Eclipse and go to the Marketplace (located under the *Help* tab)
  - Search for *"gradle"* and install ***Buildship Gradle Integration*** ([Plugin-Page](http://marketplace.eclipse.org/content/buildship-gradle-integration))
  - After the plugin is installed, relaunch Eclipse
2. Right click within *Package/Project Explorer* and select **New > Other...**
3. In the *Gradle* folder, select **Gradle Project**

  ![Gradle Project](https://i.imgur.com/74F6MgS.png)

4. Type a name for your Project and click on *Finish*. Your setup should look like this at this point:

  ![Folder Structure](https://i.imgur.com/oDJOnCm.png)

6. Delete the classes within `src/main/java` and `src/test/java`
7. Open up and edit the file `build.gradle`
8. Replace its content with the following code:

  ```gradle
  plugins {
    id 'java'
    id 'application'
    id 'com.github.johnrengelman.shadow' version '5.2.0'
  }
  
  mainClassName = 'com.example.jda.Bot'
  
  version = '1.0'
  
  sourceCompatibility = 1.8
  
  repositories {
    jcenter()
  }
  
  dependencies {
    implementation("net.dv8tion:JDA:X.X.X_XXX")
  }
  
  compileJava.options.encoding = 'UTF-8'
  ```

9. Adjust the version of JDA you want to use (see dependencies-section of file) and fill in your Main-Class as soon as you have one (the one containing your `public static void main(String[] args)` method)
10. Save the file and do the following: *Right click your project > Gradle > Refresh All*
11. Once all of the dependencies have been downloaded, create your desired packages/classes in `src/main/java` and start coding!
12. To build your project you can run `gradlew shadowJar` in a terminal of your project root and it will produce a jar filled with your compiled code and JDA included in a single jar file! The jar can be found in `build/libs`
13. [[Setup Logback|Logging-Setup]]

***
#### Maven Setup

Prerequisites: Maven-Plugin and local Maven installation

1. Create a new Maven project. (File -> New -> Other -> Maven -> Maven Project)
2. Now let's start configuring it, first off, open up your pom.xml and add the following lines right after `</description>`
  ```xml
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>
  ```
  - This will make your project support UTF-8 characters (So you can have it on Japanese servers for example) and also force Java 8, which is needed.

3. Now let's add JDA's repository so we can fetch the jar (Place this after `</properties>`)
  ```xml
  <repositories>
    <repository>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <id>jcenter</id>
      <name>jcenter-bintray</name>
      <url>https://jcenter.bintray.com</url>
    </repository>
  </repositories>
  ```

4. Now, add the dependency, make sure you change `X.X.X_XXX` to the latest version number (Check out at https://ci.dv8tion.net/job/JDA/)
  ```xml
  <dependencies>
    <dependency>
      <groupId>net.dv8tion</groupId>
      <artifactId>JDA</artifactId>
      <version>X.X.X_XXX</version>
      <type>jar</type>
      <scope>compile</scope>
    </dependency>
  </dependencies>
  ```

5. Now you need to set up the (build) maven-shade and maven-compile plugins, add the following lines right after `</dependencies>`
  - **NOTE**: The following changes will force the compiler to use Java 8 (JDA needs it), so make sure you have it installed.
  ```xml
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.5.1</version>
        <configuration>
          <source>1.8</source>
          <target>1.8</target>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>2.4.3</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
            <configuration>
              <artifactSet>
                <excludes>
                  <exclude>example</exclude> <!-- You may add jars to exclude from shading -->
                </excludes>
              </artifactSet>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
  ```

6. You are done! Now you can head to the [Javadocs](https://ci.dv8tion.net/job/JDA/javadoc/) or see examples at the [Examples](https://github.com/DV8FromTheWorld/JDA/tree/master/src/examples/java) page.
7. [[Setup Logback|Logging-Setup]]

***
#### Jar Setup

1. Download the latest (Binary) version of JDA (with Dependencies):
  - (Recommended) <https://github.com/DV8FromTheWorld/JDA/releases/>
  - (Latest/Dev) <https://ci.dv8tion.net/job/JDA/>
2. Create a new Java Project
3. Fill out the bot name, and set it to Java 8 (if available).

  ![Java 8](http://i.imgur.com/vKYZ1dC.png)

4. Right click the project, go to **Properties**
5. Click on **Java Build Path**, then click on **Libraries**, then on **Add External JARs...**

  ![Add JDA](http://i.imgur.com/tyNSwsM.png)

6. Add your downloaded **JDA-withDependencies-x.x.x_xxx.jar** and expand its properties
  - If you don't want Javadoc and source annotations, skip to 11 (not recommended).

  ![Added And Expanded](http://i.imgur.com/YMjy3ZR.png)

7. Click on **Source Attachment**, then on **Edit...**, then mark **External Locations** and click on **External File**

  ![External File](http://i.imgur.com/KW4XFn9.png)

8. Here, add your **JDA-x.x.x_xxx-sources.jar** and click on **OK**
9. Next, click on **Javadoc Location**, then on **Edit...**, then mark **Javadoc in archive** and click on **Browse**

  ![Javadoc](http://i.imgur.com/3j5MKnu.png)

10. Here, add your **JDA-x.x.x_xxx-javadoc.jar** and click on **OK**
11. [[Setup Logback|Logging-Setup]]

You Are Done! You can start by taking a look at the examples [Here](https://github.com/DV8FromTheWorld/JDA/tree/master/src/examples/java) or **Reading** the docs [Here](https://ci.dv8tion.net/job/JDA/javadoc/).
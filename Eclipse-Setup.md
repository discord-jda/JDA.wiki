# How to start developing with Eclipse

1. If you have *Eclipse IDE for Java Developers* installed, skip to **2.**, otherwise you need to install the *Buildship Gradle Integration plugin* first:
  - Open up Eclipse and go to the Marketplace (located under the *Help* tab)
  - Search for *"gradle"* and install ***Buildship Gradle Integration*** ([Plugin-Page](http://marketplace.eclipse.org/content/buildship-gradle-integration))
  - After the plugin is installed, relaunch Eclipse
- Right click within *Package/Project Explorer* and select **New > Other...**
- In the *Gradle* folder, select **Gradle Project**

  ![Gradle Project](https://i.imgur.com/74F6MgS.png)
- Type a name for your Project and click on *Finish*. Your setup should look like this at this point:

  ![Folder Structure](https://i.imgur.com/oDJOnCm.png)
- Delete the classes within `src/main/java` and `src/test/java`
- Open up and edit the file `build.gradle`
- Replace its content with the following code:

  ```java
  apply plugin: 'java'

  dependencies {
    compile 'net.dv8tion:JDA:1.2.2_139'
  }

  repositories {
    mavenCentral()  //Used for Maven Central artifacts

    //Used for JDA dependency: tritonus_dsp
    maven {
      url "http://lutece.paris.fr/nexus/content/repositories/lutece_third_party/"
    }
   
    //Used for JDA dependency: jFLAC and JAADec
    maven {
      url "https://github.com/DV8FromTheWorld/Maven-Repository/raw/master/repo"
    }
  }
  ```
- Save the file and do the following: *Right click your project > Gradle > Refresh All*
- Once all of the dependencies have been downloaded, create your desired packages/classes in `src/main/java` and start coding!
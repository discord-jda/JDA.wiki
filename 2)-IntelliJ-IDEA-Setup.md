# IntelliJ IDEA Setup

[ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)

1. [Download gradle.zip](https://www.dropbox.com/s/q4vlsqdt9eygg66/jda%20gradle%20setup%20example.zip?dl=1) and extract it
- Rename contained folder to your desired project name
- Navigate to the folder
- in the `settings.gradle` file, change the `rootProject.name` property also to your desired project name
- in the `build.gradle` file, set your `mainClassName` (if you already have one, skip this step else) and save the changes
- Open a terminal in this folder
- Type *"gradlew idea"*

  ![Console output](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/console.png)
- Open the newly created Idea project
- Locate following Message at the top right corner and press *"Import Gradle Project"*:

  ![Unlinked Gradle Project Message](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/import.png)
- In the popup-window, select *"Use auto-import"* and press OK

  ![Import Window](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/import2.png)
- Navigate to the Project Properties (Icon in top-right corner: ![Project Properties icon](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/properties.png)), add the JDK(SDK) if necceccary (1.8), and set the Language-Level to 8

  ![Project Properties window](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/properties2.png)
- Apply
- You are done!
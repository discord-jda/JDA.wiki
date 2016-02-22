# IntelliJ IDEA Setup

1. [Download gradle.zip](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/gradle.zip) (for recommended build) or [gradle2.zip](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/gradle2.zip) (for all dev-builds) and extract it
- Rename contained folder to your desired project name
- Navigate to the folder
- in the `build.gradle` file, edit the line in the dependencies section to contain desired version (e.g. 1.2.2_139) and save the changes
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
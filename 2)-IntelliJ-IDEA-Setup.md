# IntelliJ IDEA Setup

[ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)

1. [Download gradle.zip](https://www.dropbox.com/s/q4vlsqdt9eygg66/jda%20gradle%20setup%20example.zip?dl=1) and extract it
- Rename contained folder to your desired project name
- Navigate to the folder
- in the `settings.gradle` file, change the `rootProject.name` property also to your desired project name
- in the `build.gradle` file, set your `mainClassName` (if you already have one, skip this step else) and save the changes
- Open IntelliJ and click on *"Import Project"*
- Navigate to the extracted folder and select the *"build.gradle"* file
- In the popup-window, select *"Use auto-import"* and press OK

  ![Import Window](https://dl.dropboxusercontent.com/u/33175902/ideaJDA/images/import2.png)

- You are done!
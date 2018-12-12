# Working on MaryTTS 6.X in Eclipse #

## Preliminaries ##

The following has been tested on [Eclipse IDE for Java developers, release 2018-09](https://www.eclipse.org/downloads/packages/release/2018-09/r/eclipse-ide-java-developers).

### Clone the MaryTTS source code repository

Using your favorite [Git](https://git-scm.com/) tool, *clone* the MaryTTS source code repository from <https://github.com/marytts/marytts>.

### Generate Eclipse project metadata

Using your favorite text editor, edit the file `build.gradle` and append the folling lines at the end:
```groovy
allprojects{
    apply plugin: 'eclipse'
}
```

Then, run the following command in a terminal:

```
$ ./gradlew eclipse
```
On Windows, run
```
> gradlew eclipse
```

## Importing MaryTTS ##

1. Start **Eclipse Java**, and select the menu command **File > Import...**

1. Select **General > Existing Projects into Workspace**

    ![](Eclipse_Import.png)

1. In the next window, **Browse...** to the directory containing your MaryTTS source code clone, and be sure to activate the checkmark on **Options > Search for nested projects**.

    ![](Eclipse_Import_Projects.png)

1. Click **Finish**. 

## Running and/or debugging the MaryTTS Server ##

1. Choose **Run** > **Run Configurations...** (or **Run** > **Debug Configurations**)

1. Select **Java Application** and click the little **New** button

1. Set the **Name** to "Mary"

1. In the **Main** tab, set the **Project** to `marytts`

1. Set the **Main class** to `marytts.server.Mary`

1. In the **Arguments** tab, enter the following into the **VM arguments** field:

		-ea -Xmx1g -Dlog4j.logger.marytts=DEBUG,stderr -Dmary.base="${workspace_loc:marytts}/build"

1. In the **Classpath** tab, select **User Entries**, then click **Add Projects...** and select all the projects, then click **OK**.

   If you would like to add some other *installed* voice, click **Add JARs...** and select the corresponding voice jar file. If that voice has another locale than English, be sure to also click **Add Projects...** and select the corresponding language component.
   E.g., to debug MaryTTS with the German `bits1` HSMM voice (version 5.2) *installed*, add the `voice-bits1-hsmm-5.2.jar` JAR file and the `marytts-lang-de` project.

1. Click **Apply**, then click **Run** (or **Debug**)

Navigate to <http://localhost:59125/> in your web browser and as you interact with the MaryTTS server, note the `DEBUG` level output in your Eclipse console.

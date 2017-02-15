This page describes how to setup Protege in Eclipse for development. In this setup, Protege sources can be edited in Eclipse but the project is still compiled (outside of Eclipse) using maven. This configuration is most useful for developers who need to perform a few minor changes in the code. If you need to frequently modify the Protege sources, you can use [an advanced setup](/protegeproject/protege/wiki/Setup-in-Eclipse-PDE), which offers a tighter integration with Eclipse. If you are interested in developing a plugin, please visit the [Develop a Plugin](/protegeproject/protege/wiki/Develop-a-Plugin) page.

## Prerequisites
* [Eclipse](https://eclipse.org/eclipse/) - version 4.5 (Mars) or above. To get the Maven and git integration out-of-the-box, it is strongly recommended to download the packaged Eclipse for Java EE Developers ([Download Eclipse Mars Java EE](https://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2)).
* [git] (https://git-scm.com/)
* [Maven] (https://maven.apache.org/) version 3.1.0 or above.
* [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) version 1.8 or above -- required starting with Protege 5.0 beta 18.

## Get and build the source code

This guide will assume that you will get the source code in a directory called `protege`. 

1) **Clone Protege** source code from GitHub. Type in a console:

```
git clone https://github.com/protegeproject/protege.git
```

2) **Change to the protege directory**. Type in the console:

```
cd protege
```

3) **Build Protege**. Type in a console:

```
mvn clean package
```

After the build completes, a Protege Desktop distribution will be available in the following directory:
`protege/protege-distribution/target/protege-${version}-platform-independent-bin/Protege-${version}`. As an example, you may find the distribution packages are at
`protege-distribution/target/protege-5.1.1-SNAPSHOT-platform-independent/Protege-5.1.1-SNAPSHOT`

In the end, you will get a structure for the protege folder, similar to this:
```
protege
   + protege-common
   + protege-desktop
   + protege-editor-core   
   + protege-editor-owl
   + protege-launcher
   license.txt
   pom.xml
   README.md
``` 

## Setup the projects in Eclipse

1) **Start Eclipse**, optionally create a new workspace (e.g., File menu -> Switch workspace -> select a new folder name for the new workspace)

2) **Import the pom files**: File menu -> Import -> select Maven -> Existing Maven projects

In the dialog, select as root folder the protege folder that you just cloned before. Eclipse will find the master pom, as well as all the pom files from the subfolders. It will look like this:

![Import the pom files into Eclipse](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/importProjects.png)

3) **Click on Finish**, and Eclipse will create individual projects for each subfolder, it will link them to Maven and Github. After this step, the projects in Eclipse will look like this:

![Imported projects in Eclipse](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/imporedProjectsInEclipse.png)

4) **Update Maven projects**: Right-click on any project -> Maven -> Update Project ... -> select all projects, click OK. This step should fix any errors that you might have gotten after the import. Remember to update projects, each time you do a change in the pom file.

## Run Protege from Eclipse

1) **Create a new launch configuration**: At the menubar select "Run -> Run Configurations ...". The selection will open a dialog window called "Run Configurations".

Look at the left tree panel and select "Java Application" and continue clicking at the upper left corner, the "New launcher configuration" icon. The right panel will immediately show you a new configuration form. Put a name for this new configuration, e.g., "Launch Protege 5.0".

_Screenshot_:

<img src="https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/runConfigurationsDialog.png" width="800"/>

2) **Configure the launcher** by filling in each tab as showed below:

2a) __Main tab__.

Fill in the fields as scripted below:
* Project: `protege-launcher`
* Main class: `org.protege.osgi.framework.Launcher`
* Add a check mark for the two options for including system libraries and inherited mains when searching the main class.

_Screenshot_:

<img src="https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/mainTabForm.png" width="800"/>

2b) __Arguments tab__.

Fill in the fields as scripted below:
* VM arguments
```
-Dlogback.configurationFile=${workspace_loc}/protege/protege-desktop/target/protege-5.1.1-SNAPSHOT-platform-independent/protege-5.1.1-SNAPSHOT/conf/logback.xml
-DentityExpansionLimit=100000000
-Dfile.encoding=UTF-8
```
* Working directory > Other: `${workspace_loc}/protege/protege-desktop/target/protege-5.1.1-SNAPSHOT-platform-independent/protege-5.1.1-SNAPSHOT`

NOTE: Make sure you replace the `protege-5.1.1-SNAPSHOT` label according to the version you are working on.

_Screenshot_:

<img src="https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/argumentTabForm.png" width="800"/>

2c) __Classpath tab__

Add the executable JARs for Protege to run:
* Click on the "User Entries" label and then select "Add JARs..."
* Pick "protege-desktop" and run down the tree following the path `target/protege-5.1.1-SNAPSHOT-platform-independent/protege-5.1.1-SNAPSHOT/bin`
* Select both `org.apache.felix.main.jar` and `protege-launcher.jar`
* Click "OK"

_Screenshot_:

<img src="https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/classpathTabForm.png" width="800"/>

3) Select "Apply" at the bottom right corner and continue select "Run".

If Protege opens then congratulation you are now able to run Protege from Eclipse. If you want to run in the debug mode then use the "Debug" icon in Eclipse by applying the same configuration.

## Caveats
This way of running and debugging Protege in Eclipse will likely not work with hotspot replace. If you make a change in the code, you would have to run a ```maven clean package```, then refresh the projects in Eclipse, so that the changes take effect. The positive side of this launcher configuration is that it corresponds exactly to how Protege would run from the distribution.
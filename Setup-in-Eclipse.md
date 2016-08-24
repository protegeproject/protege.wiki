This page describes how to setup Protege in Eclipse for development. This page is most useful for Protege developers who work on the core system. If you are interested in developing a plugin, please visit the [Develop a Plugin](/protegeproject/protege/wiki/Develop-a-Plugin) page.

### Prerequisites ###
* [Eclipse](https://eclipse.org/eclipse/) - version 4.5 (Mars) or above. To get the Maven and git integration out-of-the-box, it is strongly recommended to download the packaged Eclipse for Java EE Developers ([Download Eclipse Mars Java EE](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr)).
* [git] (https://git-scm.com/)
* [Maven] (https://maven.apache.org/) version 3.1.0 or above.
* [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) version 1.8 or above -- required starting with Protege 5.0 beta 18.

### Get and build the source code ###

This guide will assume that you will get the source code in a directory called `protege`. 

* **Clone Protege** source code from github. Type in a console:

```git clone https://github.com/protegeproject/protege.git protege```

* **Change to the protege directory**. Type in the console:

```cd protege```

* **Build Protege**. Type in a console:

```mvn clean package```

After the build completes, a Protege Desktop distribution will be available in the following directory:
`protege/protege-distribution/target/protege-${version}-platform-independent-bin/Protege-${version}`

for example,
`protege-distribution/target/protege-5.0.0-beta-18-SNAPSHOT-platform-independent/Protege-5.0.0-beta-18-SNAPSHOT`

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

### Setup the projects in Eclipse ###

* **Start Eclipse**, optionally create a new workspace (e.g., File menu -> Switch workspace -> select a new folder name for the new workspace)

* **Import the pom files**: File menu -> Import -> select Maven -> Existing Maven projects

In the dialog, select as root folder the protege folder that you just cloned before. Eclipse will find the master pom, as well as all the pom files from the subfolders. It will look like this:

![Import the pom files into Eclipse](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/importProjects.png)

* **Click on Finish**, and Eclipse will create individual projects for each subfolder, it will link them to maven and github. After this step, the projects in Eclipse will look like this:

![Imported projects in Eclipse](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/imporedProjectsInEclipse.png)

* **Update Maven projects**: Right-click on any project -> Maven -> Update Project ... -> select all projects, click OK. This step should fix any errors that you might have gotten after the import. Remember to update projects, each time you do a change in the pom file.

### Run Protege from Eclipse ###

* **Create a lancher**: Run menu -> Run Configurations ... -> select Java Application -> click on the Create new launcher icon.

* **Configure the launcher** the following way:

Main tab:
```
Name: Protege launcher (or something else)
Project: protege-launcher
Main class: org.protege.osgi.framework.Launcher
```

Arguments tab:

It is very important to **set the working directory** to be the target folder where the protege distribution was built.

```
Working directory: ${workspace_loc:protege-desktop/target/protege-5.0.0-beta-18-SNAPSHOT-platform-independent/Protege-5.0.0-beta-18-SNAPSHOT}
```

Optionally, you may also set the following arguments in "VM Arguments":
```
-Dlogback.configurationFile=${workspace_loc:protege-desktop/target/protege-5.0.0-beta-18-SNAPSHOT-platform-independent/Protege-5.0.0-beta-18-SNAPSHOT}/conf/logback.xml 

-DentityExpansionLimit=100000000

-Dfile.encoding=UTF-8
```
Make sure you replace the "protege-5.0.0-beta-18-SNAPSHOT" in the path names with the version you are using.

The launcher should look like:

Main Tab:

![Protege launcher Main tab](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/launcherMain.png)

Arguments tab:

![Protege launcher Arguments tab](https://github.com/protegeproject/github-wiki-resources/blob/master/protege/Developer-Documentation/launcherArgs.png)

Then, **run the launcher**, and Protege should start. 

**Caveats**. This way of running and debugging Protege in Eclipse will likely not work with hotspot replace. If you make a change in the code, you would have to run a ```maven clean package```, then refresh the projects in Eclipse, so that the changes take effect. The positive side of this launcher configuration is that it corresponds exactly to how Protege would run from the distribution.
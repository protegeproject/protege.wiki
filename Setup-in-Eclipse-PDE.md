This page describes how to setup Protege in Eclipse using the Plug-in Development Environment (PDE). This method is slightly more complicated than the [[setup without PDE|Setup-in-Eclipse]], however, it has an advantage that one does not generally need to run maven once the project has been imported. In particular, incremental compilation and hot code replace in the debugger should work like for ordinary java projects in Eclipse. This setup is particularly useful for those who develop and debug the main Protege components, but can also be used for developing Protege plugins. 

These following screenshots were taken with Eclipse Oxygen on MacOS High Sierra (10.13.1). These instructions were also tested on Linux Mint Cinnamon, Linux Ubuntu 16.10, and Windows 10.

# Prerequisites

### 1. Eclipse IDE for Java Developers 

Specifically these components are necessary: Java IDE, Git client, Maven integration for Eclipse

### 2. PDE (Plug-in Development Environment)

To obtain PDE, in the top menu, select "Help" > "Install New Software". 

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/installing-software.png]]

Search for PDE, select it and click "Next". In the next window "Install Details", click "Next". Accept the license agreement and select "Finish". You will need to restart Eclipse.

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/screen-pde.png]]

### 3. ANSI Escape in Console [optional]

*([does not seem to work in MacOS High Sierra](https://bugs.eclipse.org/bugs/show_bug.cgi?id=525383))*

This plugin can be used to display the coloured Protege log messages in Eclipse console, which are shown using ANSI encoding

To install go to "Help" > "Eclipse Marketplace".

Search for "ANSI Escape in Console". When found, click "Install".

# Clone Protégé in Eclipse

Click on the "open perspective" icon in the upper right.

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/perspective.png]]

Select the "Git" perspective. Choose "clone a git repository" (button ![clone-repository-button](https://user-images.githubusercontent.com/2140361/33477766-31cf6ce6-d687-11e7-95fd-a6c426cdfdab.png))
 and enter as URI 

    https://github.com/protegeproject/protege.git

Click "Next". In the "Branch Selection" dialog select only `master` and click Next. In the "Local Destination" dialog, select a suitable destination directory and select "Finish". Finally, switch back to the "Java" perspective (the icon with the "J" on the top right). 

# Import the Protégé Projects to Eclipse workspace

In the top menu of Eclipse, select File > Import > Maven > Existing Maven Projects, click "Next". 

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/import-maven.png]]

In the "Maven Projects" dialog, indicate as "Root Directory" the directory where Protégé was cloned in the previous step, then click "Finish".

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/maven-projects.png]]

# Convert Protege projects to Plug-ins

In the left panel, right click on the project protege-common: Configure > Convert to Plug-in Projects.

(if you do not see "Convert to Plug-in Projects" under Configure then most likely Eclipse PDE is not installed)

![convert-to-plugin-projects](https://user-images.githubusercontent.com/2140361/33344388-2823efa0-d489-11e7-9ecc-b1365d4a2593.png)

Select the projects protege-common, protege-editor-core, protege-editor-owl and click "Finish".

![convert-existing-projects](https://user-images.githubusercontent.com/2140361/33344396-2b407ffa-d489-11e7-93a1-5a12cf51da16.png)

# Compile Protégé 

Rightclick on protege-parent in the package explorer, select "Maven" > "Select Maven Profiles".

![select-maven-profiles](https://user-images.githubusercontent.com/2140361/33478169-abf3e74e-d688-11e7-9eba-5547192bb8a7.png)

Tick "ide" and click "Ok".

![maven-profile-selection](https://user-images.githubusercontent.com/2140361/33344406-339b23ee-d489-11e7-9007-74316907a1df.png)

This flag tells maven to prepare files and configurations so that the projects can be used in eclipse.

Now right-click on protege-parent again, select "Run as" and choose "Maven install".

# Update the Class Path

Maven generates new MANIFEST.MF files in the META-INF folders of the projects which contain some settings for the projects class path. To apply these settings, one needs to update the class path of the projects in eclipse. Right click on protege-common: Plug-in Tools > Update Class path...

![update-classpath](https://user-images.githubusercontent.com/2140361/33344409-36946f4c-d489-11e7-86aa-efa5add99cbe.png)

Select all projects (that were converted to plugins before) > Finish.

![update-java-class-path](https://user-images.githubusercontent.com/2140361/33371596-91ae425a-d4fb-11e7-8fe8-234d23f5d081.png)

# Restore Maven Dependencies 

After updating the Plug-in class path, maven dependencies are removed from the classpath. To restore them, right click on protege-parent: Maven > Update Project...

![maven-update-project](https://user-images.githubusercontent.com/2140361/33344469-650cc3ba-d489-11e7-9ec5-eaac6c131295.png)

Ensure that all protege-* projects are selected and press OK.

![update-maven-project](https://user-images.githubusercontent.com/2140361/33344472-66fb0b14-d489-11e7-8084-778d92d54481.png)

# Remove Plug-in Dependencies [optional]

Now the classpath of each Protege project converted to Plug-in Projects will contain both `Plug-in Dependencies` and `Maven Dependencies`. However, all `Plug-in Dependencies` should be already provided in `Maven Dependencies`. To avoid unnecessary duplicates on the classpath, we can remove `Plug-in Dependencies` completely: 

Open each protege project in the Package Explorer, right click on `Plug-in Dependencies` > Build Path > Remove from Build Path. 

Alternatively, right click on each protege project > Properties > Java Build Path > select `Plug-in Dependencies` > click Remove

# Setup the Target Platform

Protégé cannot run yet: you can see some compile errors about some missing import and export packages. 

![plugin-problems](https://user-images.githubusercontent.com/2140361/33478840-fe3fe42e-d68a-11e7-8573-d1c7654057fd.png)

These packages are exported by bundles that are required for Protégé to run. We need to install these bundles in Eclipse. For this, we create a new PDE "Target Platform" definition, which is the environment in which Protégé should run. Go to:

    Preferences > Plug-in Development > Target Platform > Add...

![preferences-target-platform-add](https://user-images.githubusercontent.com/2140361/33547014-f028632a-d8e2-11e7-89ee-2b6c1d1b28f4.png)

Select the default target definition > Next

![default-target-definition](https://user-images.githubusercontent.com/2140361/33479018-b05b37f8-d68b-11e7-9d38-eff812d886eb.png)

This will add all bundles from the eclipse installation, but we will not need all of them.

Provide a name, e.g., `Protege` and press Add... to add more bundles.

![new-target-definition-add](https://user-images.githubusercontent.com/2140361/33547016-f15e4ea8-d8e2-11e7-82b6-fed85e83f987.png)

Choose Directory > Next

![target-definition-add-content](https://user-images.githubusercontent.com/2140361/33479196-847af1d6-d68c-11e7-9eb7-8b3fbb18b4dc.png)

In the field "Location:" we are going to provide a location of Protégé bundles. For this, we define a string substitution variable pointing to the location of Protégé installation. Press "Variables...":

![target-platform-add-directory-variables](https://user-images.githubusercontent.com/2140361/33547282-e878ceb6-d8e3-11e7-9b22-09bc6ff9cef2.png)

In the opened window press "Edit Variables..." > "New...", enter Name: `protege_home` and as the value **the full path** of of the following directory in the location where Protégé was cloned (or use the "Browse..." button to navigate to this location):

    protege/protege-desktop/target/protege-${version}-platform-independent/Protege-${version}

You can provide an (optional) description such as:

    The location of Protege installation

![new-string-substitution-variable](https://user-images.githubusercontent.com/2140361/33547716-4edb9c5a-d8e5-11e7-8497-9c180db877a5.png)

Press OK > "Apply and Close" > select the newly created variable `protege_home` > OK.
Uppend `/bundles` in the field "Location:"

![add-content-add-directory](https://user-images.githubusercontent.com/2140361/33548330-1ca47ab6-d8e7-11e7-9f35-a4ffe1726ac6.png)

If there is a warning "Location directory does not exist" then the `protege_home` variable is probably defined incorrectly.

Press Next. You will see a list of plug-ins from this directory (if it is empty, double check the location directory). Press Finish.

![target-platform-add-content](https://user-images.githubusercontent.com/2140361/33548521-b23a6342-d8e7-11e7-93c7-c63b97c77372.png)

Next we select the bundles that we need for running Protégé. Switch to the "Content" tab of the "New Target Definition" window. In the bottom-right corner select "Group by: Location". Deselect all bundles from "${eclipse_home}". The bundles from the "${protege_home}/bundles" directory should remain selected.

![target-definition-content](https://user-images.githubusercontent.com/2140361/33549080-a405a136-d8e9-11e7-8664-52bc12e6254e.png)

Now type in the filter text field: `org.eclipse.osgi` and select the bundle that matches this name.

![new-target-definition-eclipse-bundle](https://user-images.githubusercontent.com/2140361/33548704-6578cf7a-d8e8-11e7-8db8-69f725b88d4c.png)

Press Finish. Ensure that the newly created Protege target platform is active and press "Apply and Close"

<img width="709" alt="protege-active-target-patform" src="https://user-images.githubusercontent.com/2140361/33555311-32bef47a-d900-11e7-8dc8-af11e72d878f.png">

Next, in the top menu select Project > Clean... > Clean all projects > Clean

All compile errors should now disappear (there should be no red marks on the projects).

# Create Protégé run/debug configuration

In the top menu, select

     Run > Run Configurations... > OSGi Framework > (right click) > New

Provide a name for the configuration, such as `Protege`. 

Set the default start level is 1 and the default auto-start is true (upper right corner).

![configuration-default-start](https://user-images.githubusercontent.com/2140361/33366909-01700650-d4ed-11e7-9600-2b6c1d8fc57d.png)

In the bundles ensure that the start level of all bundles except for `org.eclipse.osgi` is set to default (0)

![run-configuration-bundles](https://user-images.githubusercontent.com/2140361/33480908-8ef8ea40-d692-11e7-9eca-d177d55c3002.png)

In the arguments tab, remove all existing entries and supply as program arguments:

    -nosplash -consoleLog

and as VM arguments (long string!):

    -Xms250M -Xmx1G -Dosgi.noShutdown=true -Declipse.ignoreApp=true -Dlogback.configurationFile=${protege_home}/conf/logback.xml -Dorg.protege.plugin.dir=${protege_home}/plugins

![run-configuration-arguments](https://user-images.githubusercontent.com/2140361/33549462-ddae1714-d8ea-11e7-82e5-4796f3732682.png)

Be careful not to introduce new spaces or line breaks! It is recommended to just copy and paste the values from the above text fields.

Next on the "Settings" tab make sure that "Clear the configuration area before launching" is checked.

![run-configurations-settings](https://user-images.githubusercontent.com/2140361/33549573-44d33f00-d8eb-11e7-8a22-aefa2a768599.png)

Now start Protégé by pressing "Run".

![protege-running](https://user-images.githubusercontent.com/2140361/33555147-8af60aa8-d8ff-11e7-9138-956d383e8753.png)

If there are no errors but Protégé does not start, double check that the default start level is set to 1 and the default auto-start set to true (see above). If all settings are fine, try the fix described in [Runtime problems](#runtime-problems).

Once the configuration has been created and used, it is accessible from the Run menu as well as the Run and Debug history.

A brief explanation for the launch configuration settings:

- the settings `default start level = 1` and `default auto-start=true` are needed to make sure that all Protégé bundles are started. When running Protégé from the command line, the project "protege-launcher" is responsible to start the bundles, but in eclipse we can only use the native eclipse OSGi launcher configuration for this.
- without `-noSplash` option, the Protégé window does not show up for some reason.
- the `-consoleLog` option is needed so that OSGi runtime errors, such as missing imports or packages, are displayed in the console
- without the `-Dosgi.noShutdown=true` switch, Protégé will close shortly after it starts
- the switch `-Declipse.ignoreApp=true` is to tell that there is no application service. Without it, an exception will be thrown like: `java.lang.IllegalStateException: Unable to acquire application service. Ensure that the org.eclipse.core.runtime bundle is resolved and started (see config.ini).`
- the switch `-Dlogback.configurationFile=${protege_home}/conf/logback.xml` points to the location of logback configuration file needed for logging
- the switch `-Dorg.protege.plugin.dir=${protege_home}/plugins` points to the location where Protégé plugins should be installed (see [Protege Plugins](#protege-plugins)).
- finally, the Setting `Clear the configuration area before launching` ensures that no information persists between the runs. This is especially important when changing configurations or external files, such as adding or removing bundles.

# Protege Plugins

If Protégé runs from the PDE configuration created above, it is possible to install plugins from the Protégé interface. In this case, the installed plugins will be placed in the location defined by the `org.protege.plugin.dir` java preference key. In our debug/run configuration, we set this location to the plugins directory of the Protégé installation, but one can, in principle, use any other directory: 

    -Dorg.protege.plugin.dir=${protege_home}/plugins 

To work from Protégé, however, the plugins saved in this directory have to be included in the list of bundles of the run/debug configuration. In the following, we demonstrate how to do that.

Start Protégé using the run/debug configuration created as described in the previous section.
From the Protégé menu open File > Check for plugins...
Select the "DL Query" plugin and press "Install".

![automatic-update-dl-query](https://user-images.githubusercontent.com/2140361/33555111-65e6367a-d8ff-11e7-8697-f8a879f4dbc5.png)

Although Protégé says that "Updates will take effect when you next start Protege", we can verify that the installed plugin is already loaded in Protégé. Open Window > Tabs > DL Query:

![window-tabs-dl-query](https://user-images.githubusercontent.com/2140361/33555078-4a53c292-d8ff-11e7-9b99-84f4a7e1de53.png)
![protege-dl-query-tab](https://user-images.githubusercontent.com/2140361/33556257-8c464a86-d903-11e7-8311-4fdf24e418af.png)

Now if we quit Protégé and start it again, we will no longer see this tab. This is because the DL Query plugin is not yet present in the list of plug-ins of the Protégé run/debug configuration. To add the plugin, we need to modify the target platform definition [created before](#setup-target-platform). 

Open Preferences > Plug-in Development > Target Platform > Protege (double click or press "Edit...")

In the Locations tab press "Add..." > select "Directory" 

![preferences-target-platform-add-directory](https://user-images.githubusercontent.com/2140361/33554947-eda6ee16-d8fe-11e7-86a6-6cb991c8a924.png)

Press "Next" and enter the Location:

    ${protege_home}/plugins

Press "Finish". In the "Content" tab of the "Edit Target Definition" window select "Group by: Location" in the bottom right corner and select all plugins in the "${protege_home}/plugins" location. 

![target-platform-content-plugins](https://user-images.githubusercontent.com/2140361/33554911-cfb4a6be-d8fe-11e7-884a-232fdbfceb31.png)

Press "Finish" > "Apply and Close".


Finally, open the Protege run/debug configuration and select the new bundles in the Target Platform, ensuring that they have the default Start Level and Auto-Start.

![run-configurations-protege-bundles-dl-query](https://user-images.githubusercontent.com/2140361/33554823-83343c50-d8fe-11e7-880d-8e71470529ec.png)

After pressing "Run" the "DL Query" tab should appear in the Protégé Window > Tabs menu.

We can also verify that the DL Query plugin is loaded by opening the Protégé log.

<img width="682" alt="protege-log" src="https://user-images.githubusercontent.com/2140361/33554765-52a28272-d8fe-11e7-808f-616f2bb93b98.png">

To see how the list of plugins can be extended, let us now add another plugin Cellfie from the Protégé File > Check for plugins... menu.

<img width="754" alt="install-cellfie-plugin" src="https://user-images.githubusercontent.com/2140361/33579944-b314d34c-d94b-11e7-8e01-82f1fda9e753.png">

Close Protégé. Open Eclipse Preferences > Plug-in Development > Target Platform > Add... > Edit

In the Protégé target definition switch to the Content tab, select "Group by: Location" in the bottom right corner, and check "cellfie" under the ${protege_home}/plugins location:

<img width="666" alt="protege-target-definition-cellfie" src="https://user-images.githubusercontent.com/2140361/33580924-395576de-d94f-11e7-8989-886d883874ca.png">

Press "Finish" > "Apply and Close"

Now open the Protégé run configuration, check "cellfie" in the list of Bundles, and press "Run":

<img width="728" alt="protege-run-configuration-cellfie" src="https://user-images.githubusercontent.com/2140361/33581096-c7f3b446-d94f-11e7-81de-2ba6ff0ba00d.png">

The cellfie plugin should be loaded, which can be verified from the Protégé log and from the Protégé Tools menu: 

<img width="656" alt="protege-log-cellfie" src="https://user-images.githubusercontent.com/2140361/33581370-e712abb0-d950-11e7-9824-f78cfecfb6b9.png">

<img width="594" alt="protege-tools-cellfie" src="https://user-images.githubusercontent.com/2140361/33602077-86dfab86-d9ae-11e7-86e4-671c33649cf1.png">

# Troubleshooting

### Runtime problems

If after running the Protégé configuration you see in the console errors like this:

    !MESSAGE FrameworkEvent ERROR
    !STACK 0
    org.osgi.framework.BundleException: Exception in org.eclipse.core.internal.registry.osgi.Activator.start() of bundle org.eclipse.equinox.registry.
    	at org.eclipse.osgi.internal.framework.BundleContextImpl.startActivator(BundleContextImpl.java:800)
    	at org.eclipse.osgi.internal.framework.BundleContextImpl.start(BundleContextImpl.java:729)
    	at org.eclipse.osgi.internal.framework.EquinoxBundle.startWorker0(EquinoxBundle.java:933)
    	at org.eclipse.osgi.internal.framework.EquinoxBundle$EquinoxModule.startWorker(EquinoxBundle.java:309)
    	...
    Caused by: java.lang.NullPointerException
    	at org.eclipse.core.internal.runtime.ResourceTranslator.getResourceBundle(ResourceTranslator.java:69)
    	at org.eclipse.core.internal.runtime.ResourceTranslator.getResourceBundle(ResourceTranslator.java:61)
    	at org.eclipse.core.internal.registry.osgi.EclipseBundleListener.addBundle(EclipseBundleListener.java:177)
    	...
    Root exception:
    java.lang.NullPointerException
    	at org.eclipse.core.internal.runtime.ResourceTranslator.getResourceBundle(ResourceTranslator.java:69)
    	at org.eclipse.core.internal.runtime.ResourceTranslator.getResourceBundle(ResourceTranslator.java:61)
    	at org.eclipse.core.internal.registry.osgi.EclipseBundleListener.addBundle(EclipseBundleListener.java:177)
    	...
    	at org.eclipse.equinox.launcher.Main.run(Main.java:1499)
    	at org.eclipse.equinox.launcher.Main.main(Main.java:1472)

It probably means that some bundles did not start. Check that in the run configuration all bundles have the default (0) start level.

If (especially after changes) when running the configuration you see some **`ClassNotFoundException`** on the console, but there are no error messages in the workspace, try the following:

1. Duplicate the run configuration: Run > Run Configurations > right click on the Protege configuration created on the last step > Duplicate. 
2. Delete the previous configuration: right click on the previous configuration > Delete.
3. [optional] Select the new configuration and at the top of the window change the field "Name" to the previous value, e.g., `Protege`.
4. With the new configuration selected, press Run at the bottom right corner.

It seems like the PDE configuration occasionally gets corrupted and copying the configuration can fix the problems.

### Compilation errors
If (especially after changes) you have **compilation errors** or **missing required dependencies**, try the following steps:

1. Refresh projects in the workspace: File > Refresh or F5
2. Update maven configuration: Right click on a project > Maven > Update Project... > Add out-of-date > OK
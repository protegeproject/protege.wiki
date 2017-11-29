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

Select the "Git" perspective. Choose "clone a git repository" and enter as URI 

    https://github.com/protegeproject/protege.git

Click "Next". In the "Branch Selection" dialog select only `master` and click Next. In the "Local Destination" dialog, select a suitable destination directory and select "Finish". Finally, switch back to the "Java" perspective (the icon with the "J" on the top right). 

# Import the Protégé Projects to Eclipse workspace

In the top menu of Eclipse, select File > Import > Maven > Existing Maven Projects, click "Next". 

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/import-maven.png]]

In the "Maven Projects" dialog, indicate as "Root Directory" the directory where Protégé was cloned in the previous step, then click "Finish".

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/maven-projects.png]]

# Convert the main Protege projects to bundles

In the left panel, right click on the project protege-common: Configure > Convert to Plug-in Projects.

(if you do not see "Convert to Plug-in Projects" under Configure then most likely Eclipse PDE is not installed)

![convert-to-plugin-projects](https://user-images.githubusercontent.com/2140361/33344388-2823efa0-d489-11e7-9ecc-b1365d4a2593.png)

Select the projects protege-common, protege-editor-core, protege-editor-owl and click "Finish".

![convert-existing-projects](https://user-images.githubusercontent.com/2140361/33344396-2b407ffa-d489-11e7-93a1-5a12cf51da16.png)

# Compile Protégé 

Rightclick on protege-parent in the package explorer, select "Maven" > "Select Maven Profiles".

![select-maven-profiles](https://user-images.githubusercontent.com/2140361/33344400-2d9eaa60-d489-11e7-872a-81dc63530a9a.png)

Tick "ide" and click "Ok".

![maven-profile-selection](https://user-images.githubusercontent.com/2140361/33344406-339b23ee-d489-11e7-9007-74316907a1df.png)

This flag tells maven to prepare files and configurations so that the projects can be used in eclipse.

Now right-click on protege-parent again, select "Run as" and choose "Maven install".

# Update Class Path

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

# Import other Protégé bundles to Eclipse workspace

In the top menu, select

    File > Import > Plug-in Development > Plug-ins and Fragments

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/select-plugin-import.png]]

In the field "Import from > Directory", select the following directory in the location where Protégé was cloned:

    protege/protege-desktop/target/protege-${version}-platform-independent/Protege-${version}/bundles

Under "Plug-ins and Fragments to Import" tick the first option:
* "Select from all plug-ins and fragments found at the specified location"

Under "Import As" tick the first option:
* "Binary projects" 

Click "Next". 

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/plugin-import.png]]

Then move all Plug-ins from the left to the right window except for those that start with

org.protege.

(those will be used from the Eclipse workspace and Eclipse installation)

Press "Finish".

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/thirdparty-selection.png]]

# Ignore cyclic dependencies in bundles

Some imported binary bundles have cyclic dependencies, which result in eclipse error messages such as:

     A cycle was detected in the build path of project 'slf4j.api'. The cycle consists of projects {ch.qos.logback.classic, slf4j.api, jul.to.slf4j, log4j.over.slf4j, org.eclipse.jgit, org.semanticweb.owl.owlapi}

However, these cycles do not pose any problems since we are not going to compile these projects (they are already binary).

One can change these messages to warnings in Preferences > Java > Compiler > Building > Build path problems > Circular dependencies.

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/circular.png]]

It is recommended to assign all imported binary projects to a separate working set (select projects > right click > Assign Working Sets...) so that they can be hidden in the project explorer (if in "Top Level Elements" it is selected "Working Sets").

# Fix a problem with org.apache.commons.io bundle version numbers

In the org.apache.commons.io package, select the "Referenced Libraries" folder and click on commons-io.jar -> META-INF -> MANIFEST.MF. Select the part that starts with "Export-Package:" and copy it to the (other) META-INF/MANIFEST.MF file that is located at the root of the org.apache.commons.io package (replace the whole content of the "Export-Package:" section, be careful not to introduce spaces or line breaks!). (Apparently, when importing the bundle, the newly created manifest is generated with different version numbers than those that are included in the original manifest.)

After this step there should be no errors in eclipse workspace (no red marks).

# Avoid multiple inclusion of SLF4J on classpath

Go to the META-INF/MANIFEST.MF file in the bundle ch.qos.logback.classic and delete the line:
    Bundle-ClassPath: logback-classic.jar

If this is not done later there can be warning messages on the console: `SLF4J: Class path contains multiple SLF4J bindings.` It appears that Eclipse finds logback-classic.jar two times: once on the classpath Plug-in Dependencies and second time in the MANIFEST.MF file.

# Create Protégé run/debug configuration

In the top menu, select

     Run > Run Configurations... > OSGi Framework > (right click) > New

Provide a name for the configuration, such as `Protege`. 

Set the default start level to 1 and the default auto-start to true (upper right corner).

![configuration-default-start](https://user-images.githubusercontent.com/2140361/33366909-01700650-d4ed-11e7-9600-2b6c1d8fc57d.png)

In the bundles list: 
* select all workspace bundles (that were added in the previous steps),
* deselect all Target Platform bundles,
* set all their start levels to default (0),
* uncheck "Validate Bundles automatically prior to launching" at the bottom.

![run-configurations-bundles](https://user-images.githubusercontent.com/2140361/33366910-036604aa-d4ed-11e7-9291-7ba665aae49d.png)

In the arguments tab, remove all existing entries and supply as program arguments

    -nosplash -consoleLog

and as VM arguments

    -Xms250M -Xmx1G -Dosgi.noShutdown=true -Dlogback.configurationFile=${workspace_loc:protege-desktop/src/main/logging/conf/logback.xml} -Declipse.ignoreApp=true

![run-configurations-arguments](https://user-images.githubusercontent.com/2140361/33366912-04b657d8-d4ed-11e7-9c89-404102e90809.png)

Be careful not to introduce unnecessary spaces or line breaks! Just copy and paste from the above fields.

Now start Protégé using Run.

[[https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/protege/Developer-Documentation/protege-up.png]]

If there are no errors but Protege does not start, double check that the default start level is set to 1 and the default auto-start set to true (see above). If all settings are fine, try the fix described in [Runtime problems](#runtime-problems).

Once the configuration has been created and used, it is accessible from the Run menu as well as the Run and Debug history.

# Protege Plugins

If Protégé runs from the PDE configuration created above, one cannot install plugins from the Protégé interface. All plugins have to be installed as bundles in the eclipse workspace. The easiest way to do so is to first start Protégé from the location it was cloned:

    protege/protege-desktop/target/protege-${version}-platform-independent/Protege-${version}/ 

Then install the plugins from the Protégé interface as usual. The plugins will be then downloaded in the `bundles` sub-directory. After that, the plugins need to be imported in eclipse as binary project [as described above](#import-other-protégé-bundles-to-eclipse-workspace). After that, the plugins should work from Protégé started from the PDE configuration.

Also note that the plugins and bundles installed as eclipse binary project will not listed be in the Protégé log as they are loaded through a different mechanism than when Protégé is started from the command line. 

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
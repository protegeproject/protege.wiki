This page describes how to setup Protege in Eclipse using the Plug-in Development Environment (PDE). This method is slightly more complicated than the [[setup without PDE|Setup-in-Eclipse]], however, it has an advantage that one does not generally need to run maven once the project has been imported. In particular, incremental compilation and hot code replace in the debugger should work like for ordinary java projects in Eclipse. This setup is particularly useful for those who develop and debug the main Protege components, but can also be used for developing Protege plugins. 

These following screenshots were taken with Eclipse Oxygen on MacOS High Sierra (10.13.1). These instructions were also tested on Linux Mint Cinnamon, Linux Ubuntu 16.10, and Windows 10.

# Prerequisites

### 1. Eclipse IDE for Java Developers 

Specifically these components are necessary: Java IDE, Git client, Maven integration for Eclipse

### 2. PDE (Plug-in Development Environment)

To obtain PDE, in the top menu, select "Help" > "Install New Software". 

<img width="743" alt="install-new-software" src="https://user-images.githubusercontent.com/2140361/33655662-ff67339c-da73-11e7-84bc-8dda4d229779.png">

Select Work with: "--All Available Sites--", in the search field enter "pde", check "Eclipse Plugin Development Tools".

<img width="641" alt="install-pde" src="https://user-images.githubusercontent.com/2140361/33655887-ac266fa8-da74-11e7-9daf-b72c85ab99a8.png">

Click "Next". Accept the license agreement and select "Finish". We will need to restart Eclipse (but can do it after installing other plugins).

### 3. ANSI Escape in Console [optional]

<del>([does not seem to work in MacOS High Sierra](https://bugs.eclipse.org/bugs/show_bug.cgi?id=525383))</del>

This plugin can be used to display the coloured Protege log messages in Eclipse console, which are shown using ANSI encoding

To install go to "Help" > "Eclipse Marketplace".

<img width="744" alt="eclipse-marketplace" src="https://user-images.githubusercontent.com/2140361/33656023-120011c6-da75-11e7-99f4-939fbba07b02.png">

Search for `ansi escape in console`. When found, click "Install" > accept the license > finish > restart Eclipse.

<img width="671" alt="ansi-escape-in-console" src="https://user-images.githubusercontent.com/2140361/33656115-5ec295ce-da75-11e7-8fb6-49677268a21f.png">

# Clone Protégé in Eclipse

Click on the "open perspective" icon <img width="24" alt="open-perspective-icon" src="https://user-images.githubusercontent.com/2140361/33656966-1f3535c6-da78-11e7-8d71-4c828eeba6d5.png">
in the upper right or from the top menu go to: 

    Window > Perspective > Open Perspective > Other...

<img width="580" alt="eclipse-open-perspective" src="https://user-images.githubusercontent.com/2140361/33656592-c8a6bbb8-da76-11e7-914f-799d6413800c.png">

Select the "Git" perspective <img width="37" alt="screen shot 2017-11-30 at 11 26 25" src="https://user-images.githubusercontent.com/2140361/33657055-6301c2ce-da78-11e7-8d17-633b0bea9fff.png">
. Choose "clone a git repository" <img width="20" alt="clone-git-repository" src="https://user-images.githubusercontent.com/2140361/33657213-dd84c244-da78-11e7-8537-814bbf45dec5.png"> and enter as URI: 

    https://github.com/protegeproject/protege.git

Click "Next". In the "Branch Selection" dialog select only the `master` branch and click Next. In the "Local Destination" dialog, select a suitable destination directory and select "Finish". Finally, switch back to the "Java" perspective <img width="20" alt="java-perspective" src="https://user-images.githubusercontent.com/2140361/33657338-4c5abd0e-da79-11e7-8f78-05034df8b9cc.png"> (in the top right corner). 

# Import the Protégé Projects to Eclipse

In the top menu of Eclipse, select File > Import > Maven > Existing Maven Projects, click "Next". 

<img width="587" alt="import-existing-maven-projects" src="https://user-images.githubusercontent.com/2140361/33657748-865aabbc-da7a-11e7-9658-1134bec54d62.png">

In the "Maven Projects" dialog, indicate as "Root Directory" the directory where Protégé was cloned in the previous step, ensure that all protege projects are selected, and click "Finish".

<img width="820" alt="import-maven-projects" src="https://user-images.githubusercontent.com/2140361/33657601-1f1c7912-da7a-11e7-84e9-4f5d8c494499.png">

# Convert Protege projects to Plug-ins

In the left panel, right click on the project protege-common: Configure > Convert to Plug-in Projects.

(if you do not see "Convert to Plug-in Projects" under Configure then most likely Eclipse PDE is not installed)

<img width="646" alt="convert-to-plugin-projects" src="https://user-images.githubusercontent.com/2140361/33657900-095bd77a-da7b-11e7-92ed-335bff315491.png">

Select the projects protege-common, protege-editor-core, protege-editor-owl and click "Finish".

<img width="554" alt="convert-existing-projects" src="https://user-images.githubusercontent.com/2140361/33657971-48c440aa-da7b-11e7-81c7-eb39ef872f1e.png">

# Compile Protégé 

Rightclick on protege-parent in the package explorer, select "Maven" > "Select Maven Profiles".

<img width="676" alt="select-maven-profiles" src="https://user-images.githubusercontent.com/2140361/33658065-984db98a-da7b-11e7-87fd-9df7cb52e103.png">

Tick "ide" and click "Ok".

<img width="554" alt="select-maven-profiles-ide" src="https://user-images.githubusercontent.com/2140361/33658110-ccd35c8c-da7b-11e7-8d12-e4248280a977.png">

This flag tells maven to prepare files and configurations so that the projects can be used in eclipse.

Now right-click on protege-parent again, select "Run as" and choose "Maven install" to compile Protégé.

<img width="605" alt="run-as-maven-install" src="https://user-images.githubusercontent.com/2140361/33658160-02eb24e4-da7c-11e7-8128-1a944ff8cd8f.png">

# Update the Class Path

Maven generates new MANIFEST.MF files in the META-INF folders of the projects which contain some settings for the projects class path. To apply these settings, one needs to update the class path of the projects in eclipse. 

Right click on protege-common: Plug-in Tools > Update Class path...

<img width="543" alt="plugin-tools-update-classpath" src="https://user-images.githubusercontent.com/2140361/33658377-c11f4ca6-da7c-11e7-9e22-495741c05e49.png">

Select all projects (that were converted to plugins before) > Finish.

<img width="573" alt="update-java-classpath" src="https://user-images.githubusercontent.com/2140361/33658420-f0ed9686-da7c-11e7-9aba-c10df30ee65d.png">

# Restore Maven Dependencies 

After updating the Plug-in class path, maven dependencies are removed from the classpath. 

To restore them, right click on protege-parent: Maven > Update Project...

<img width="595" alt="maven-update-project" src="https://user-images.githubusercontent.com/2140361/33658525-4d6c8a16-da7d-11e7-9b68-ca823b6f91ec.png">

Ensure that all protege-* projects are selected and press OK.

<img width="637" alt="update-maven-project" src="https://user-images.githubusercontent.com/2140361/33658571-7e43f6ce-da7d-11e7-8b45-30495b8ecd5d.png">

# Remove Plug-in Dependencies [optional]

Now the classpath of each Protege project converted to Plug-in Projects will contain both `Plug-in Dependencies` and `Maven Dependencies`. However, all `Plug-in Dependencies` should be already provided in `Maven Dependencies`. To avoid unnecessary duplicates on the classpath, we can remove `Plug-in Dependencies` completely: 

Open each protege project in the Package Explorer, right click on `Plug-in Dependencies` > Build Path > Remove from Build Path. 

<img width="726" alt="remove-from-the-build-path" src="https://user-images.githubusercontent.com/2140361/33658665-d34d22da-da7d-11e7-9e2a-97330fee142e.png">

Alternatively, right click on each protege project > Properties > Java Build Path > select `Plug-in Dependencies` > click Remove

# Setup the Target Platform

Protégé cannot run yet: you can see some compile errors about some missing import and export packages. 

<img width="895" alt="compile-problems" src="https://user-images.githubusercontent.com/2140361/33658843-67932908-da7e-11e7-8134-4eedef6222d5.png">

These packages are exported by bundles that are required for Protégé to run. We need to install these bundles in Eclipse. For this, we create a new PDE "Target Platform" definition, which is the environment in which Protégé should run. Go to:

    Preferences > Plug-in Development > Target Platform > Add...

<img width="693" alt="preferences-target-platform" src="https://user-images.githubusercontent.com/2140361/33659030-03fa47cc-da7f-11e7-849b-63b86d055af5.png">

Select the default target definition > Next

<img width="679" alt="target-definition-default" src="https://user-images.githubusercontent.com/2140361/33659117-47a70d16-da7f-11e7-9bb0-0dbc5a61443f.png">

This will add all bundles from the eclipse installation, but we will not need all of them.

Provide a name, e.g., `Protege` and press Add... to add more bundles.

<img width="687" alt="new-target-definition-location" src="https://user-images.githubusercontent.com/2140361/33659237-ba8cdaa4-da7f-11e7-8630-eb59cb112b29.png">

Choose Directory > Next

<img width="682" alt="new-target-definition-add-content" src="https://user-images.githubusercontent.com/2140361/33659304-0273a424-da80-11e7-8d6c-ec94223a2cd1.png">

In the field "Location:" we are going to provide a location of Protégé bundles. For this, we define a string substitution variable pointing to the location of Protégé installation. Press "Variables...":

<img width="682" alt="new-target-definition-add-content-variables" src="https://user-images.githubusercontent.com/2140361/33659424-6ce304bc-da80-11e7-94ef-20ce487e3a53.png">

In the opened window press "Edit Variables..." > "New...", enter Name: `protege_home` and as the value **the full path** of of the following directory in the location where Protégé was cloned (or use the "Browse..." button to navigate to this location):

    protege/protege-desktop/target/protege-${version}-platform-independent/Protege-${version}

You can provide an (optional) description such as:

    The location of Protege installation

<img width="939" alt="new-string-substitution-variable" src="https://user-images.githubusercontent.com/2140361/33659677-60e6907e-da81-11e7-9b6a-39fd4635e8cc.png">

Press OK > "Apply and Close" > Cancel.

In the "Location:" filed of the "Add Content" window now enter

    ${protege_home}/bundles/

<img width="682" alt="target-platform-add-content-location-protege-home" src="https://user-images.githubusercontent.com/2140361/33659786-cdafaa4c-da81-11e7-8e39-00e2def918a1.png">

If there is a warning "Location directory does not exist" then the `protege_home` variable is probably defined incorrectly.

Press Next. You will see a list of plug-ins from this directory (if it is empty, double check the location directory). Press Finish.

<img width="683" alt="new-target-definition-preview-content" src="https://user-images.githubusercontent.com/2140361/33659901-3d8cd92a-da82-11e7-82ae-8cba5a629487.png">

Next we select the bundles that we need for running Protégé. Switch to the "Content" tab of the "New Target Definition" window. In the bottom-right corner select "Group by: Location". Deselect all bundles from "${eclipse_home}". The bundles from the "${protege_home}/bundles" directory should remain selected.

<img width="694" alt="new-target-definition-content" src="https://user-images.githubusercontent.com/2140361/33659996-9a976734-da82-11e7-90e7-413fbe5a2bac.png">

Now type in the filter text field: `org.eclipse.osgi` and select the bundle that matches this name.

<img width="680" alt="select-org-eclipse-osgi" src="https://user-images.githubusercontent.com/2140361/33660082-e753ba00-da82-11e7-8e33-d6f99a714152.png">

Press Finish. Ensure that the newly created Protege target platform is active and press "Apply and Close"

<img width="667" alt="target-patform-protege-active" src="https://user-images.githubusercontent.com/2140361/33660183-43959374-da83-11e7-8b2d-bc013fbdea56.png">

Next, in the top menu select Project > Clean... > Clean all projects > Clean

All compile errors should now disappear (there should be no red marks on the projects).

# Create Protégé run/debug configuration

In the top menu, select

     Run > Run Configurations... > OSGi Framework > (right click) > New

Provide a name for the configuration, such as `Protege`. 

Set the default start level is 1 and ensure that the default auto-start is true (in the upper right corner).

<img width="378" alt="default-start-level-autostart" src="https://user-images.githubusercontent.com/2140361/33660280-9d52b7d4-da83-11e7-9f73-0213a5b6f4ce.png">

In the bundles ensure that the start level of all bundles except for `org.eclipse.osgi` is set to default (0)

<img width="849" alt="run-configurations-bundles" src="https://user-images.githubusercontent.com/2140361/33660588-a69b5b2e-da84-11e7-9744-7d0e63e6547e.png">

In the arguments tab, remove all existing entries and supply the Pogram arguments:

    -nosplash -consoleLog

and as VM arguments (mind the long string!):

    -Xms250M -Xmx1G -Dosgi.noShutdown=true -Declipse.ignoreApp=true -Dlogback.configurationFile=${protege_home}/conf/logback.xml -Dorg.protege.plugin.dir=${protege_home}/plugins

<img width="708" alt="run-configuration-arguments" src="https://user-images.githubusercontent.com/2140361/33660705-13a65c28-da85-11e7-8947-076694d3824c.png">

Be careful not to introduce new spaces or line breaks! It is recommended to just copy and paste the values from the above text fields.

Next on the "Settings" tab make sure that "Clear the configuration area before launching" is checked.

<img width="685" alt="run-configuration-settings" src="https://user-images.githubusercontent.com/2140361/33660790-744c4d76-da85-11e7-8538-7e6df4045f2e.png">

Now start Protégé by pressing "Run".

<img width="611" alt="protege-runs" src="https://user-images.githubusercontent.com/2140361/33660877-c21f52dc-da85-11e7-8aca-74a7cc39f1db.png">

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

# Protege Plugins [optional]

If Protégé runs from the PDE configuration created above, it is possible to install plugins from the Protégé interface. In this case, the installed plugins will be placed in the location defined by the java preference key `org.protege.plugin.dir`. In our debug/run configuration, we set this location to the plugins directory of the Protégé installation, but one can, in principle, use any other directory: 

    -Dorg.protege.plugin.dir=${protege_home}/plugins 

To work from Protégé, however, the plugins saved in this directory have to be included in the list of bundles of the run/debug configuration. In the following, we demonstrate how to do that.

Start Protégé using the run/debug configuration created as described in the previous section.

From the Protégé menu open File > Check for plugins...
Select the "Cellfie" plugin and press "Install".

<img width="675" alt="install-cellfie-plugin" src="https://user-images.githubusercontent.com/2140361/33662550-64419bb4-da8c-11e7-8d0a-66344fa4d396.png">

After the installation, Protégé warns that "Updates will take effect when you next start Protege". However, if we quit and start Protégé again, there will be still no new menu "Tools > Create axioms from Excell workbook..." that the plugin should add. This is because the Cellfie plugin is not yet present in the list of plug-ins of the Protégé run/debug configuration. To add the plugin, we need to modify the target platform definition [created before](#setup-target-platform). 

Open Preferences > Plug-in Development > Target Platform > Protege (double click or press "Edit...")

In the Locations tab press "Add..." > select "Directory" 

<img width="798" alt="target-platform-add-content" src="https://user-images.githubusercontent.com/2140361/33662837-a871419e-da8d-11e7-997a-560d8efcb3c2.png">

Press "Next" and enter the Location:

    ${protege_home}/plugins

Press "Finish". In the "Content" tab of the "Edit Target Definition" window select "Group by: Location" in the bottom right corner and select all plugins in the "${protege_home}/plugins" location. 

<img width="790" alt="target-definition-content-plugins" src="https://user-images.githubusercontent.com/2140361/33662935-27ee82ba-da8e-11e7-8557-7c2060ef2ba2.png">

Press "Finish" > "Apply and Close".


Finally, open the Protege run/debug configuration and select the new bundles in the Target Platform, ensuring that they have the default Start Level and Auto-Start.

<img width="820" alt="run-configuration-cellfie" src="https://user-images.githubusercontent.com/2140361/33665389-14fd737e-da97-11e7-80dc-dee091158a09.png">

After pressing "Run" the "Create axioms from Excell workbook..." menu should appear in the Protégé Tools menu.

<img width="590" alt="protege-tools-create-axioms-from-excell" src="https://user-images.githubusercontent.com/2140361/33665568-a610618c-da97-11e7-8e6c-1326fcdfec74.png">

We can also verify that the Cellfie plugin is loaded by opening the Protégé log:

<img width="691" alt="protege-log-cellfie" src="https://user-images.githubusercontent.com/2140361/33665657-f761e0ec-da97-11e7-926f-8ce8f2b6428f.png">

To see how the list of plugins can be extended, let us now install another plugin "DL Query" from the Protégé File > Check for plugins... menu.

<img width="683" alt="install-dl-query-plugin" src="https://user-images.githubusercontent.com/2140361/33665899-9ac4cab0-da98-11e7-8ded-139b236c04d6.png">

After installing, close Protégé. Open Eclipse Preferences > Plug-in Development > Target Platform > Protege > Edit

In the Protégé target definition switch to the Content tab, select "Group by: Location" in the bottom right corner, and check "org.coode.dlquery" under the ${protege_home}/plugins location:

<img width="702" alt="target-platform-content-org-coode-dlquery" src="https://user-images.githubusercontent.com/2140361/33666187-8c9fdd02-da99-11e7-952c-917c48423380.png">

Press "Finish" > "Apply and Close"

Now open the Protégé run configuration, check "org.coode.dlquery" in the list of Bundles, and press "Run":

<img width="805" alt="run-configuration-dl-query" src="https://user-images.githubusercontent.com/2140361/33666364-0d1d86f0-da9a-11e7-9b4f-52615cd4c8f2.png">

The DL Query plugin should be loaded, which can be verified by the presence of the "Window > Tabs > DL Query" menu of Protégé: 

<img width="589" alt="window-tabs-dl-query" src="https://user-images.githubusercontent.com/2140361/33666650-fac8db02-da9a-11e7-8773-403505a79db4.png">

<img width="624" alt="protege-dl-query" src="https://user-images.githubusercontent.com/2140361/33666654-fd2f766c-da9a-11e7-9075-9e0194fe26f3.png">

We can also verify that the DL Query plugin is loaded by opening the Protégé log:

<img width="669" alt="protege-log-dl-query" src="https://user-images.githubusercontent.com/2140361/33666728-2e9cce84-da9b-11e7-8d5b-80b6b6b3749c.png">

# Editing and Debugging

With the setup described above it is possible to make modifications in Protégé sources and run Protégé with these modifications without manually re-complining the project (by maven). Furthermore, debugging and even [hot code replace](https://wiki.eclipse.org/FAQ_What_is_hot_code_replace%3F) should work in Eclipse as for ordinary Java projects. 

To illustrate these capabilities, start Protégé in debug mode. Press the icon <img width="21" alt="debug-icon" src="https://user-images.githubusercontent.com/2140361/33719238-618fc056-db60-11e7-8064-0cdff69841ad.png"> in the Eclipse toolbar or select from the top menu:

    Run > Debug 

In the opened Protégé window, switch to the tab "Entities":

<img width="768" alt="entities-nothing-selected" src="https://user-images.githubusercontent.com/2140361/33720469-531b865a-db64-11e7-9ac7-735f993c02ba.png">

Suppose we want to change the text "Nothing Selected" on the right to "Empty". This text is configured in the class `org.protege.editor.owl.ui.util.NothingSelectedPanel` (which could be found by searching for occurrences of "Nothing Selected").

<img width="526" alt="nothing-selected-panel" src="https://user-images.githubusercontent.com/2140361/33719639-b5d6b5f6-db61-11e7-844b-963475633441.png"> 

Change the value of this string as follows:

    public static final String NOTHING_SELECTED = "Empty";

and save the file. Return to the Protégé window, switch to the tab "Active Ontology" and back to "Entities". The text should now change:

<img width="768" alt="entities-empty" src="https://user-images.githubusercontent.com/2140361/33720510-71bf79b8-db64-11e7-903c-be1145e2ef49.png">

The code has been replaced in the running application. Not every source modification, though, can be handled by hot code replace. If we, for example, change the border colour to blue, the Protégé window will not be updated.

    private static final Color BORDER_COLOR = Color.BLUE;

However, the changes will be applied next time we start Protégé:

<img width="768" alt="nothing-selected-blue-border" src="https://user-images.githubusercontent.com/2140361/33720859-90090460-db65-11e7-98a0-8793b8e7e736.png">

Note that the hot code replace works only if Protégé starts in the debug mode!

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
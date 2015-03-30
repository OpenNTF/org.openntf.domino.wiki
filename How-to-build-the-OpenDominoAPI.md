This is a short description how to build the OpenNF Domino API. It describes how to:
* install Eclipse
* checkout a branch
* build the ODA with Maven

Installing Required Software
----------------------------

This section is for beginners; you can skip this if you already have a working Eclipse installation.

1. Install Eclipse Kepler or above
 * Download [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/keplersr2)
 * Extract the ZIP file to `D:\OpenNTF\eclipse` (or any other folder you want)
 * Open Eclipse, specify a workspace directory (e.g. `D:\OpenNTF\workspace`)

2. (Optional) Install the XPages SDK
 * Download the [XPages SDK](http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20SDK%20for%20Eclipse%20RCP/releases/B6ADC46F6BC7340586257B4B005F0FF5)
 * In Eclipse goto 'Help' > 'Install new Software', select 'Add' > 'Archive' and select the downloaded 'XPagesSDK1.1.zip'
 * Install the Feature that is contained in the zip archive and restart eclipse

3. (Optional) Configuring the XPages SDK

 You need either a installed server and client on your machine or some folders from an existing installation. Here I describe which folders are to copy as my test machine has no installed Notes/Domino 9. Of course you can directly point to your server directory. This means: IF you have a SERVER AND CLIENT installed on your machine, DON'T COPY THESE FOLDERS!
  * Copy the folder `%CLIENT_PROGRAM%\framework` to `D:\OpenNTF\client\framework`
  * Copy the folder `%CLIENT_PROGRAM%\osgi` to `D:\OpenNTF\client\osgi`
  * Copy the folder `%SERVER_PROGDIR%\osgi` to `D:\OpenNTF\server\osgi`
  * In Eclipse, goto 'Window' > 'Preferences' > 'XPages SDK' . Select the Installation folders `D:\OpenNTF\client` and `D:\OpenNTF\server`. Data folders may stay empty. Check 'Automatically create JRE'
  * In Preferences menu, select 'Plug-in Development' > 'Target Platform' and add two Target Platforms based on Template 'Domino Install Target' and 'Notes Install Target'

 Now you have an Eclipse where you can start developing XSP-plugins
 (Of course you can point to an existing Notes/Domino installation on the same machine)

4. Configure Maven/Tycho in Eclipse
 * Add the "Luna" repository. Goto 'Help' > 'Install new Software' > 'Add': http://download.eclipse.org/releases/luna/ otherwise, you cannot install Maven for eclipse. See also [here](http://stackoverflow.com/questions/24479109/maven-for-eclipse-1-5-0-plugin-cannot-be-installed-under-kepler)
 * Goto 'Help' > 'Eclipse Marketplace'. Search for "Maven Integration for Eclipse (Luna and newer) 1.5".
 * In Window\Preferences menu, select 'Maven' > 'Discovery' > 'Open Catalog' and install "Tycho Configurator"

5. Install GIT and clone the ODA
 * Download [SourceTree](http://www.sourcetreeapp.com/) (or any other GIT tool) 
 * Install SourceTree: You do not need to create a Bitbucket account or add a SSH key in this step.
 * Add a new project archive
 * Source URL: https://github.com/OpenNTF/org.openntf.domino.git
 	* Note: currently, the `master` branch is not Maven-ized. Choose one of the other branches, such as `nathan`, `paul_new`, or `jesse`
 * Dest Path: D:\OpenNTF\org.openntf.domino
 * (Optional) Add additonal remote origins: (e.g. https://github.com/rpraml/org.openntf.domino)
 * Check out a working commit -- TODO --

Importing Projects Into Eclipse
-------------------------------

Select 'File' > 'Import' > 'Maven' > 'Existing Maven Projects'. Select the folder `D:\OpenNTF\org.openntf.domino`. Import all maven projects. If some projects are greyed out, delete those from your Eclipse workspace first.

Downloading and Configuring the IBM Domino Update Site
------------------------------------------------------

To build the project, Maven requires access to Domino plugins in a usable format. IBM has provided [a downloadable update site on OpenNTF](http://openntf.org/main.nsf/project.xsp?r=project/IBM%20Domino%20Update%20Site%20for%20Build%20Management) to serve this need. To set it up, download the latest release and extract it to a known path on your computer, such as `D:\OpenNTF\IBMUpdateSite`.

Next, configure your local Maven `settings.xml` to specify a property in the current profile named `notes-platform` that points to this directory (the one containing `artifacts.jar`). For example:

	<?xml version="1.0"?>
    <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
        <profiles>
            <profile>
                <id>main</id>
                <properties>
                    <notes-platform>file://D:/OpenNTF/IBMUpdateSite</notes-platform>
                </properties>
            </profile>
        </profiles>
        <activeProfiles>
            <activeProfile>main</activeProfile>
        </activeProfiles>
    </settings>

This settings file is located in the `.m2` directory of your home directory. Using Eclipse, it can be accessed from a link in the Preferences:

![](Eclipse-Maven-Config.png)

If you did not install the XPages SDK as above, you will also need to configure Eclipse to point to this update site in the Target Platform. This can be accomplished by editing the current Target Platform (or creating a new active one) and adding the downloaded folder as a "Directory" type location:

![](Target-Platform.png)

Required Java Versions and Environments
---------------------------------------

Currently, several components of the API require Java 6 to compile and will throw compilation errors relating to abstract methods if compiled with a newer version. On Windows, the JRE that ships with Notes and Domino (found in the `jvm` folder in the Notes/Domino installation directory) will suit. On Mac OS X, [Apple's Java runtime](https://support.apple.com/kb/dl1572?locale=en_US) is Java 6 and will still function on recent OS releases.

If you did not install the XPages SDK as above, you will also need to create a JRE named specifically `XPages Domino JRE`, pointing to the Java 6 runtime:

![](XPages-Domino-JRE.png)

Additionally, this runtime should be marked as the default Execution Environment for JavaSE-1.6:

![](Execution-Environment.png)

When running the Maven build from the command line, it is similarly important to run Maven using the Java 6 JRE. For example (on Mac OS X):

	$ export JAVA_HOME=/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home
    $ mvn install

Building and Accessing the API
------------------------------

Once the build environment is configured, the API can be built and packaged by running a Maven install, either from the command line via `mvn install` or via the "Run As" menu when right-clicking the `domino` project in Eclipse:

![](Maven-Install.png)

If the build is successful, an update site suitable for importing into an Update Site NSF or installing in Designer directly will be available as:

 * org.openntf.domino/domino/org.openntf.domino.updatesite/target/site

Note: it is important to **not** build using the normal Eclipse mechanism of opening the site.xml file in the update site and using the "Build" button. Unfortunately, this is a limitation of Eclipse's interaction with Maven.

Eclipse Maven Errors
--------------------

In a fresh Eclipse installation, after importing the Maven projects, it is possible that it will complain about missing lifecycle connectors. To fix this, hover over each error it mentions in the `pom.xml` files and choose the quick fix that searches for lifecycle connectors, then follow the installation process.
This is a short description how to build the OpenDominoAPI. It describes how to 
* install Eclipse
* checkout a branch
* build the dominoP2-Repository needed for maven
* build the ODA with maven

## Installing Required Software
This section is for beginners, you can skip this if you already have a working Eclipse installation

1. Install Eclipse Kepler 
 * Download [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/keplersr2)
 * Extract the ZIP file to `D:\OpenNTF\eclipse` (or any other folder you want)
 * Open Eclipse, specify a workspace directory (e.g. `D:\OpenNTF\workspace`)

2. Install the XPages SDK
 * Download the [XPages SDK](http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20SDK%20for%20Eclipse%20RCP/releases/B6ADC46F6BC7340586257B4B005F0FF5)
 * In Eclipse goto 'Help' > 'Install new Software', select 'Add' > 'Archive' and select the downloaded 'XPagesSDK1.1.zip'
 * Install the Feature that is contained in the zip archive and restart eclipse

3. Configuring the XPages SDK

 You need either a installed server and client on your machine or some folders from an existing installation. Here I describe which folders are to copy as my test machine has no installed notes/domino 9. Of course you can directly point to your server directory. This means: IF you have a SERVER AND CLIENT installed on your machine, DON'T COPY THESE FOLDERS!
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
 * Install SourceTree: You do not need to create a bitbucket account or add a SSH key in this step.
 * Add a new project archive
  * Source URL: https://github.com/OpenNTF/org.openntf.domino.git
  * Dest Path: D:\OpenNTF\org.openntf.domino
  * Add additonal remote origins: (e.g. https://github.com/rpraml/org.openntf.domino)
 * check out a working commit -- TODO --

## Importing projects into Eclipse
 * Select 'File' > 'Import' > 'Maven' > 'Existing Maven Projects'. Select the folder `D:\OpenNTF\org.openntf.domino`. Import all maven projects. If some projects are greyed out, delete it from your eclipse workspace first.

## Building the DominoP2Repository
Maven needs everything in a Repository, it cannot use the files that are installed in the server's or client's program directory. As these files are property of IBM, we cannot distribute them. So you must build your repository yourself.

 * Import additional Projects with 'File' > 'Import' > 'General' > 'Existing Projects into Workspace'
  Select dominoP2.feature + dominoP2.update to build your dominoP2 repository
 * setup a new Target platform: Go to 'Plugin Development' > 'Target Platform', create a new one, based on "Notes Install Target"
 * Delete the '${rcp_data}\applications\eclipse' entry. Now there should be one entry '${rcp_target}' with ~500 plugins.
 * Now, add these folders in the given order, otherwise you may get signature problems. (Type is Installation)
  * `D:\OpenNTF\client\framework\shared\eclipse\plugins`
  * `D:\OpenNTF\server\osgi\rcp\eclipse\plugins`
  * `D:\OpenNTF\server\osgi\shared\eclipse\plugins`

  **The Order is VERY VERY important.** Client must be first, because IBM ships a wrongly signed schema/ExtensionBundle.exsd file with the server's com.ibm.commons package!
 * Change the name to "Maven P2 Target" or something similar
 * After reload, you should be able to build the "dominoP2.update" project (right click: site.xml / Plugin-Developement / Build site)
 * Now send a prayer to heaven and run the "domino/dominoInstall.launch"
 * You may have to create the file `%USERPROFILE%\.m2\settings.xml` with the following content:

> 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <localRepository>C:\Users\praml\.m2\repository</localRepository>
    <pluginGroups />
    <proxies />
    <servers />
    <mirrors />
    <profiles>
        <profile>
            <id>default</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <notes-platform>file:///D:\Daten\GitHub\java\openntf\dominoP2.update</notes-platform>
            </properties>
        </profile>
    </profiles>
</settings>
```
(Adjust the paths accordingly)

If everything works, you should have a working updatesite now



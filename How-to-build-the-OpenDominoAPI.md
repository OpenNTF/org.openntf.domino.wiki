# How to build the ODA
this is a short description how to build the OpenDominoAPI

## Installing Required Software

1. Install Eclipse Kepler 
 * Download [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/keplersr2)
 * Extract the ZIP file to `D:\OpenNTF\eclipse` (or any other folder you want)
 * Open Eclipse, specify a workspace directory (e.g. `D:\OpenNTF\workspace`)

2. Install the XPages SDK
 * Download the [XPages SDK](http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20SDK%20for%20Eclipse%20RCP/releases/B6ADC46F6BC7340586257B4B005F0FF5)
 * In Eclipse goto 'Help' > 'Install new Software', select 'Add' > 'Archive' and select the downloaded 'XPagesSDK1.1.zip'
 * Install the Feature that is contained in the zip archive and restart eclipse

3. Configuring the XPages SDK
You need either a installed server and client on your machine or some folders from an existing installation. Here I describe which folders are to copy as my test machine has no installed notes/domino 9
 * Copy the folder `%SERVER_PROGDIR\osgi` to `D:\OpenNTF\server\osgi`
 * Copy the folder `%CLIENT_PROGRAM\osgi` to `D:\OpenNTF\client\osgi`
 * Copy the folder `%CLIENT_PROGRAM\framework` to `D:\OpenNTF\client\framework`
 * In Eclipse, goto 'Window' > 'Preferences' > 'XPages SDK' . Select the Installation folders `D:\OpenNTF\client` and `D:\OpenNTF\server`. Data folders are empty. Check 'Automatically create JRE'
 * In Preferences menu, select 'Plug-in Development' > 'Target Platform' and add two Target Platforms based on Template 'Domino Install Target' and 'Notes Install Target'

 Now you have an Eclipse where you can start developing XSP-plugins
 (Of course you can point to an existing Notes/Domino installation on the same machine)


4 Install GIT
 * Download [SourceTree](http://www.sourcetreeapp.com/) (or any other GIT tool) 

# FRC 2018 - Installation Instructions and Notes

***
## Table of Contents
**[JAVA](#JAVA)**

1. [Install Java JDK](#Install_Java_JDK)

**[Eclipse](#Eclipse)**

2. [Install Eclipse Oxygen](#Install_Eclipse_Oxygen)

3. [Set up the JDK in eclipse](#Set_up_the_JDK_in_eclipse)

4. [Configure Eclipse](#Configure_Eclipse)

**[FRC Software](#FRC_Software)**

5. [Install the FRC Update](#Install_the_FRC_Update)

**[Motor Controller Libraries](#Motor_Controller_Libraries)**

6. [Install CTRE Libraries](#Install_CTRE_Libraries)

7. [Install Mindsensor Libraries](#Install_Mindsensor_Libraries)


***

<a name="JAVA"></a>
### JAVA
<a name="Install_Java_JDK"></a>

1. Install Java JDK (version jdk-8u162-windows-x64 but not Java 9!)

<a name="Eclipse"></a>
### Eclipse

<a name="Install_Eclipse_Oxygen"></a>

2. Install Eclipse Oxygen (4.7)

   1. Extract Oxygen zip file

   2. Move (copy) the extracted "eclipse" folder to Program Files\   (not "eclipse-java-oxygen-2-win32-x86_64") 
   
   3. Within the eclipse folder you'll see the file "eclipse.exe". You can right-click on "eclipse.exe" and select "Pin to start menu" to make it easier to run eclipse without having to find the installation location.
   
   4. Start Eclipse (it will be on your start menu if you chose to pin it from the previous step.) 
   
   5. Use the default workspace location and select ok

<a name="Set_up_the_JDK_in_eclipse"></a>

3. Set up the JDK in eclipse
   
   1. In Eclipse, Select Windows from the menu bar, then Preferences.
   
   2. Choose "Java" preferences in the list on the left of the Preferences window, then "Installed JREs".
   
   3. Be sure that the installed JDK is selected (make sure the "Location" field includes jdk 8 or 1.8, the name field may be the same in either location). This will enable eclipse to build Java programs for the RoboRIO. Without this setting you will see error messages about the JRE path not being set correctly.

<a name="Configure_Eclipse"></a>

4. Configure Eclipse

   1. set the "Save automatically before build" setting.
      
      1. Go to Window -> Preferences -> General -> Workspace -> 

      2. Check Save automatically before build -> <Apply> or <Apply and Close>

   2. Set Automatic updates

      1. Go to Window -> Preferences -> Install/Update -> Automatic Updates. 

      2. Check the box at the top to Automatically find new updates and notify me. Select the radio button to Look for updates each time Eclipse is started. Then click <Apply> or <Apply and Close>.

   3. Install the development plugins (online option)

      1. Select "Help"

      2. Click "Install new software".

      3. From here you need to add a software update site, the location where the plugins will be downloaded. Push the "Add..." button then fill in the "Add Repository" dialog with:

         - Name: FRC Plugins

         - Location: http://first.wpi.edu/FRC/roborio/release/eclipse/

      4. Click "OK".

      5. Selecting the correct plugins

         - Click the arrows if necessary to expand the "WPILib Robot Development" menu.

         - Select "Robot Java Development"

         - Click Next, then Next again on the next page, then click the radio button to accept the license agreement and click Finish

         - If you receive a Security Warning prompt, click "Install Anway" to continue.

         - When prompted, restart Eclipse. After Eclipse restarts and you select your Workspace (if prompted) you will see a dialog that says Installing Java. This details the installation progress of the plugins, wait for the install to complete before proceeding. This dialog should only appear when the plugins are first installed or updated.

<a name="FRC_Software"></a>
### FRC Software (includes Driver Station / FRC Utilities / Shuffleboard )
<a name="Install_the_FRC_Update"></a>

5. Install the FRC Update ( FRCUpdateSuite_2018.1.0.zip)

   1. Make sure Eclipse is closed.

   2. Open " FRCUpdateSuite_2018.1.0.zip". Double click on the setup icon to launch the installer. Location: https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599671-installing-the-frc-update-suite-all-languages

   3. The Update installer may prompt that .NET Framework 4.6.2 needs to be updated or installed. Follow prompts on-screen to complete the installation, including rebooting if requested. Then resume the installation of the NI FRC Update, restarting the installer if necessary.

   4. Click "Yes" if a Windows Security prompt appears. Click "Next" on the splash screen that appears.

   5. On Product List, Click "Next". There is no need to de-select "LabVIEW Update" for C++ or Java teams, if you do not have the base LabVIEW installation (because you are not programming in LabVIEW) this installation will be skipped automatically.

   6. On Product Information, Un-check the box, then Click "Next". If you see a screen asking to disable Windows Fast Startup, leave it at the recommended option (disable Fast Startup) and click Next.

   7. On Product Notification, Click "Next".

   8. On User Information

      1. Full Name: **AGHS Eagle Robotics Team 1388**

      2. Organization: **Eagle Robotics Team 1388**

      3. Serial Number: **M83X16068**

      4. Click "Next".

   9. On License Agreements. Select "I accept..." then click "Next".

   10. On License Agreements (pg 2). Select "I accept..." then click "Next".

   11. On Product Information: "FRC Driver Station", click "Next".

   12. On Installation Summary, Make sure the box is checked to "Run License Manager..." then click "Finish"

   13. NI User Account

      1. Email : **aghseaglerobotics<i></i>@gmail.com**

      2. Password: **Team1388**

   14. FRC 2018 Update Suite Licensing Wizard. 

      1. Enter activation code(NB8Q-FNZG-G9KQ-W9FJ-WF68), Click "Activate", Click "Next", Click "Close"

      2. "You must restart your computer...". Click "Yes"

<a name="Motor_Controller_Libraries"></a>
### Motor Controller Libraries

<a name="Install_CTRE_Libraries"></a>

6. Install CTRE Libraries (Talon SRX & Victor SPX)

   1. Run the CTRE framework installer ( CTRE Phoenix Framework v5.2.1.1.exe ) Location: http://www.ctr-electronics.com/talon-srx.html#product_tabs_technical_resources

   2. Add Javadoc if using Java

      1. Eclipse Java users will have to add the Javadoc manually whenever creating or working with a new project to fully utilize the intellisense when programming. Steps can be found below.

      2. In Ecplipse, Using the Package Explorer in the Java view, navigate through your new project to the "Referenced Libraries" tab. From there, you will both find CTRE_Phoenix.jar and CTRE_Phoenix-sources.jar. 

      3. Right click on CTRE_Phoenix.jar and select properties. From there, you will navigate to the Java Source Attachment window. 

      4. Click on the "Variable" button and Create a new variable by clicking on "New..." 

      5. From there you should see a "Edit Variable" window as seen below. Start off by using the exact name of "CTRE_Phoenix.sources". Then clicking on "File..", navigate to the CTRE_Phoenix-sources.jar file, which is generally found within C:\Users'AccountName'\wpilib\user\java\lib 

      6. Now exit all windows by clicking on "OK". Verify that the Javadoc has been installed by hovering over any of the Phoenix Framework API which should bring up a small window with information about the API's functionality, parameters, return. It also grants the ability to go to the API's source location. 

<a name="Install_Mindsensor_Libraries"></a>

7. Install Mindsensor Libraries

   1. Download here (updated libraries for 2018): http://mindsensors.com/largefiles/FIRST/mindsensors2018.zip

   2. Installation the mindsensor library:

      1. Locate 'wpilib' folder on your computer (this is generally here: C:/Users/username/wpilib)
('username' is folder for the user that is logged in.)

      2. Open folder 'wpilib/user',

      3. Unzip the downloaded zip file,

      4. This zip has 'user' folder, copy contents of 'user' folder to your wpilib/user folder. 
(if there is a conflict with existing files, replace them with newly downloaded files).


 

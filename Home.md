Product details can be found at [the-hermes-standard-smema-adaptor.info](https://www.the-hermes-standard-smema-adaptor.info/)

## SMEMA Hermes Adaptor
* Quentin - SMT Single Lane - [Datasheet](https://www.the-hermes-standard-smema-adaptor.info/datasheets/SMEMA-Hermes-Adaptor-Mk3SL45-Datasheet.pdf)
* Austin - SMT Dual Single Lane

## Quick Start
Out-the-box, the main setup procedure will be
* Connecting to the Adaptor via Ethernet
* Set a Username and Password for the MultiPlug ECP administration account
* Sideload the MultiPlug.Ext.Hermes software license
* Set the IP Address of the Upstream and Downstream Hermes Equipment 
* Set the Adaptor's IP Address to be static or dynamic

## MultiPlug MultiPlug.Ext.Hermes Software Extension
The Adaptor's main MultiPlug extension is MultiPlug.Ext.Hermes and has it's own [Wiki Page.](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki)

## Maintenance Tasks
While setup is simple, we encourage you to familiar yourself with maintenance tasks such as:
* Flashing a new [operating system image](Operating-System-Image) to the SD Card via a USB Memory Stick.
* Backing up and Restoring Recipes
* Updating MultiPlug, or any Extension at Runtime using either a Internet connection, or sideloading a update file
* Connecting to the Adaptor via USB, when a network connection is not available
* Reading and Downloading log files
* Using a MultiPlug Discovery application (Windows or Android) to remotely monitor the Adaptor

## MultiPlug Extensions
Out-the-box and included on the [operating system software image](Operating-System-Image) will be a set of MultiPlug Extensions with some default recipes. You can always install other Extensions to increase functionality of your MultiPlug installation on the Adaptor.

* [What MultiPlug Extensions and what they do](MultiPlug-Extensions)

## Recipes
Recipes are the configurations for the individual MultiPlug Extensions which builds up the software solution of the Adaptor. They can be downloaded from a MultiPlug instance to keep as a backup or a golden recipe for other installations. Recipes can then be sideloaded (restored) using the same process. The Extension Multiplug.Ext.Recipe.File provides this functionality. Quick start Recipes are available to download below.

* [Quick start Recipes](MultiPlug-Recipes)

## Downloads
### Operating System
* [SMEMA Hermes Adaptor Operating System Image](Operating-System-Image)

### Extensions
You can also download here and sideload the following Extensions

* [MultiPlug.Ext.Hermes](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Hermes/)
* [MultiPlug.Ext.RasPi.GPIO](https://www.nuget.org/api/v2/package/MultiPlug.Ext.RasPi.GPIO/)
* [MultiPlug.Ext.Network.Sockets](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Network.Sockets/)
* [MultiPlug.Ext.RasPi.Config](https://www.nuget.org/api/v2/package/MultiPlug.Ext.RasPi.Config)
* [MultiPlug.Ext.SerialPort](https://www.nuget.org/api/v2/package/MultiPlug.Ext.SerialPort/)

### Productivity Apps
MultiPlug Network discovery Apps:

* [For Microsoft Windows](https://windows.multiplug.app/)
* [For Android](https://play.google.com/store/apps/details?id=uk.britishsystems.multiplug)

### MultiPlug Edge Computing Platform (ECP)

If you want to create your own image, or install MultiPlug on a different computer:

* [For Microsoft Windows](https://github.com/British-Systems/MultiPlug/releases/latest/download/MultiPlug-2.2-install.exe)
* [For Linux](https://apt.multiplug.app/)


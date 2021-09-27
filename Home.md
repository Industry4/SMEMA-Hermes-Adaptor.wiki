## SMEMA Hermes Adaptor
* Quentin - SMT Single Lane
* Austin - SMT Dual Single Lane

Product details can be found at [the-hermes-standard-smema-adaptor.info](https://www.the-hermes-standard-smema-adaptor.info/)
## Quick Start
Out-the-box, the main setup procedure will be
* Connecting to the Adaptor via Ethernet or USB
* Set a Username and Password for the MultiPlug administration account
* Sideload the MultiPlug software license  
* Sideload the MultiPlug.Ext.Hermes software license
* Set the IP Address of the Upstream and Downstream Hermes Equipment 
* Optionally set the Adaptor's IP Address to be static or dynamic (Default is 192.168.86.1)
* Optionally set the WiFi Country

While setup is simple, we encourage you to familiar yourself with maintenance tasks such as:
* Flashing a new system software image to the USB drive.
* Backing up and Restoring Recipes
* Updating MultiPlug, or any Extension at Runtime using either a Internet connection, or sideloading a update file
* Connecting to the Adaptor via USB, when a network connection is not available
* Reading and Downloading log files
* Using a MultiPlug Discovery application (Windows or Android) to remotely monitor the Adaptor

## MultiPlug Extensions
Out-the-box and included on the system software image will be the following MultiPlug Extensions. You can always install other Extensions to increase functionality of your MultiPlug installation on the Adaptor.

### MultiPlug.Ext.Hermes
* Creation of Lanes, by default Quentin has 1, Austin has 2. 
* All Hermes Standard Configurations
* Monitoring App for production line operators 
### MultiPlug.Ext.Network.Sockets
* Network Socket Endpoints and Clients
* Sets the IP Address of Up and Downline hermes equipment of both lanes if applicable  
### MultiPlug.Ext.RasPi.GPIO
* Access to the hardware I/O of the Adaptor. In most situations this will not need to be changed. For solution engineers only. 
### MultiPlug.Ext.RasPi.Config
* Setting of network host names
* Setting of the Adaptor IP Address
* Displays the resources of the Adaptor
### MultiPlug.Ext.Ports
* Read and Write to the Adaptor's serial port. Useful for Conveyor integration and Barcode scanning. 

## Recipes
Recipes are the configurations for the individual MultiPlug Extensions which builds up the software solution of the Adaptor. They can be downloaded from a MultiPlug instance to keep as a backup or a golden recipe for other installations. Recipes can then be sideloaded (restored) using the same process. The Extension Multiplug.Ext.Recipe.File provides this functionality. Quick start Recipes are available to download below.

* [Quick start Recipes](MultiPlug-Recipes)
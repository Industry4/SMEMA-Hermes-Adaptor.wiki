Product details can be found at [the-hermes-standard-smema-adaptor.info](https://www.the-hermes-standard-smema-adaptor.info/). 

<p align="center">
  <img src="https://user-images.githubusercontent.com/14904422/204606799-0099bd32-698d-4c82-855b-a71765e921e6.jpg" />
</p>

## Software Wiki
The software that runs on this Adaptor has **[it's own Wiki page](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki)** and software related tutorials will be populated there. Also see: [The Hermes Standard OEM Integration Options](https://www.youtube.com/watch?v=M-qtlJRsTUU).

This software can run on other devices including directly on other [OEM manufacturing equipment](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17) speeding up IPC-Hermes-9852 upgrades. 
* [List of **Open** Software Enhancements and Issues](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues)
* [List of Completed in 1.0.33](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/26?closed=1)
* [List of Completed in 1.0.32](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/25?closed=1)
* [List of Completed in 1.0.31](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/24?closed=1)
* [List of Completed in 1.0.30](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/23?closed=1)
* [List of Completed in 1.0.29](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/22?closed=1)
* [List of Completed in 1.0.28](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/21?closed=1)
* [List of Completed in 1.0.27](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/20?closed=1)
* [List of Completed in 1.0.26](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/19?closed=1)
* [List of Completed in 1.0.25](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/18?closed=1)
* [List of Completed in 1.0.24](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/17?closed=1)
* [List of Completed in 1.0.23](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/16?closed=1)
* [List of Completed in 1.0.22](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/15?closed=1)
* [List of Completed in 1.0.21](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/14?closed=1)
* [List of Completed in 1.0.20](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestone/13?closed=1)

## Datasheets
* Quentin - SMT Single Lane - [Datasheet](https://www.the-hermes-standard-smema-adaptor.info/datasheets/SMEMA-Hermes-Adaptor-Mk3SL45-Datasheet.pdf)
* Austin - SMT Dual Single Lane

## Newsletter and Software Update Notifications
We will issue notifications of software updates via email newsletter. The original purchaser of the Adaptor will have already been added to our email list for these newsletters, however it's recommended to add yourself if you are other members of the manufacturing team.  

* **[Sign up Here](http://eepurl.com/h8unBf)**
* [Newsletter: 30 April 2025](https://mailchi.mp/39cd3402843a/multiplug-ext-hermes-26)
* [Newsletter: 08 November 2023](https://mailchi.mp/7e51045ef928/multiplug-ext-hermes-22)
* [Newsletter: 13 July 2023](https://mailchi.mp/bac6a4bf7c6f/multiplug-ext-hermes-19)
* [Newsletter: 1 December 2022](https://mailchi.mp/36fd4aafd637/multiplug-ext-hermes-1-0-14)
* [Newsletter: 29 September 2022](https://mailchi.mp/6aa3bb5ec976/multiplug-ext-hermes-1-0-11)
* [Newsletter: 19 August 2022](https://mailchi.mp/e2fa5ee89a9b/smema-hermes-adaptor-software-updates-multiplugexthermes-1010-resent)

## Quick Start
A [Quick Start tutorial YouTube video](https://www.youtube.com/watch?v=XGyG1Z2MZOE) is available to watch and we encourage you to subscribe [to the channel](https://www.youtube.com/@smema-hermes-adaptor) to receive notifications of the latest updates.

The video details:
1. **Reserve IP Address** - Ask your IT team to Reserve a IP Address based on the MAC Address found on the box. This will give the Adaptor a static IP Address. To set a Local Static IP (not recommended) see [this tutorial.](https://github.com/Industry4/MultiPlug.Ext.RasPi.Config/wiki/How-to-Set-a-Static-IP-Address)
2. **Install and use the Windows Discovery App** - https://windows.multiplug.app/
3. **Set a Super User Username and Password for MultiPlug** - Don't use sensitive passwords
4. **Set the IP Address and Port Number of the Upstream Hermes Machine.** - `/extensions/multiplug.ext.network.sockets/`
![image](https://github.com/Industry4/SMEMA-Hermes-Adaptor/assets/14904422/063ae2f3-8131-4328-9d12-8b69da277e25)
5. **Set the Port Number of the Downstream Hermes Machine.** - `/extensions/multiplug.ext.network.sockets/`
![image](https://github.com/Industry4/SMEMA-Hermes-Adaptor/assets/14904422/8b046322-785b-452d-a8de-1d1fc195723a)

6. **Change the Hermes Machine ID and Lane** - (Optional) `/extensions/multiplug.ext.hermes/lane/setup/?id=lan1`

![image](https://github.com/Industry4/SMEMA-Hermes-Adaptor/assets/14904422/dba8eb5c-1980-4c1e-87ba-60d447384677)

7. **Install the MultiPlug.Ext.Hermes software licence** - _(may not be required)_ `/extensions/multiplug.ext.hermes/about/` [See below](#software-licensing)
8. **Restart the Adaptor** - `/apps/MultiPlug.Ext.Hermes/IPC-HERMES-9852-Gateway/`

![image](https://github.com/Industry4/SMEMA-Hermes-Adaptor/assets/14904422/204fb29d-efd7-4e3b-91a0-8c15a1f03c3e)


## Videos
**[SMEMA Hermes Adaptor YouTube Channel](https://www.youtube.com/@smema-hermes-adaptor)**

* [Unboxing and Setup](https://www.youtube.com/watch?v=XGyG1Z2MZOE)
* [Software Updates](https://www.youtube.com/watch?v=rSQmxAHE0kE)
* [Dummy IPC-Hermes-9852 Data Creation](https://www.youtube.com/watch?v=0TOfC8s5gog)
* [Using Barcode Readers](https://www.youtube.com/watch?v=rp2wOcEeGMQ)
* [Importing IPC-Hermes-9852 data via Files](https://www.youtube.com/watch?v=xv27JUbjiSQ)
* [IPC-Hermes-9852 Supervisory System Connection](https://www.youtube.com/watch?v=2EfqQJldHMo)
* [IPC-Hermes-9852 Data Validation](https://www.youtube.com/watch?v=yMGi6DfeNEA)
* [Merging and Adding Hermes Data](https://www.youtube.com/watch?v=1_xGdDKjems)
* [SMT Product Recipe Changeover](https://www.youtube.com/watch?v=d2MaOTMSlO8)
* [Downloading Production Data as a File](https://www.youtube.com/watch?v=S-mRU6tPw-k)
* [Using MultiPlug Hermes Events](https://www.youtube.com/watch?v=rGgOtl16zEc)
* [IPC-Hermes-9852 Commands](https://www.youtube.com/watch?v=b_4Hbly44h8)
* [Programmable Events for Signal Towers](https://www.youtube.com/watch?v=Yvh61pWa_wY)
* [SMT Inspection Stations](https://www.youtube.com/watch?v=rM60g3qIzIc)
* [Moving Data between SMEMA Hermes Adaptors](https://www.youtube.com/watch?v=prRoBOfIhBg)
* [Checking for Software Updates](https://www.youtube.com/watch?v=3ZwGhbYU-vA)
* [The Hermes Standard OEM Integration Options](https://www.youtube.com/watch?v=M-qtlJRsTUU)
* [Split Barcodes to the Hermes Standard](https://www.youtube.com/watch?v=utqNHajQlZw)
* [Product Launch Live Stream during Productronica 2021](https://www.youtube.com/watch?v=jpe8JdGhGuk)

**[SMEMA Adaptor Family YouTube Channel](https://www.youtube.com/@smema-adaptor-family)**

* [SMEMA Adaptor Family Hardware Maintenance](https://www.youtube.com/watch?v=iKxkLiZsn-4)
* [Upgrading to MultPlug 2.2.82](https://www.youtube.com/watch?v=n3Sr2vnmQS8)

## How Tos
* [How to Back Up and Restore Recipe Settings](How-to-Back-Up-and-Restore-Recipe-Settings)
* [How to Wipe all Settings (Recipes) and Load Factory Defaults](How-to-Wipe-all-Settings-(Recipes)-and-Load-Factory-Defaults)
* [How to set the IP Address via DCHP](https://github.com/Industry4/MultiPlug.Ext.RasPi.Config/wiki/How-to-Set-a-DCHP-IP-Address)
* [How to set a Static IP Address](https://github.com/Industry4/MultiPlug.Ext.RasPi.Config/wiki/How-to-Set-a-Static-IP-Address)
* [How to Update MultiPlug](How-to-Update-MultiPlug)

## Fine Details
* [Operating System Passwords](Operating-System-Passwords)
* [Network Hostname and WiFi SSID Defaults](Network-Hostname-and-WiFi-SSID-Defaults)
* [IP Address Defaults](IP-Address-Defaults)

## SMEMA Connections
![SMEMA-Warning-Web](https://github.com/Industry4/SMEMA-Hermes-Adaptor/assets/14904422/8e4b5efc-2b4f-41c2-ad62-f8b466480811)


* [SMEMA RJ12 Dongle Wiring Pin Out](SMEMA-RJ12-Dongle-Wiring-Pin-Out)

## Power Supply
* USB-C 5V 3A
* [Mains Input](https://www.4ir.uk/products/smema-adaptor-family-usb-c-power-supply/)
* [PoE Power Supply](https://www.4ir.uk/products/smema-adaptor-family-poe-power-supply/) - Requires a PoE (Power over Ethernet) Switch

## MultiPlug.Ext.Hermes Software Extension
The Adaptor's main MultiPlug extension is MultiPlug.Ext.Hermes and it has it's own Support pages:
### Setup & Tutorials
* [MultiPlug.Ext.Hermes Wiki](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki)
### Software Bugs & Roadmap Enhancements
* [MultiPlug.Ext.Hermes Issues](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues)
### Software Licensing
* [4IR.UK Licensing Portal](https://www.4ir.uk/support/licensing/hermes/)
1. You will need the **License key**, which can be found as the UUID on the page `/extensions/multiplug.ext.raspi.config/hat/`
2. and the **Device ID** which can be found on the page `/extensions/multiplug.ext.hermes/about/` or just click the link 'Get a License via a software reseller' on that page.


## MultiPlug Edge Computing Platform
The Adaptor's platform software is [MultiPlug](https://www.multiplug.app/) and it has it's own Support pages:
### Setup & Tutorials
* [MultiPlug Wiki](https://github.com/British-Systems/MultiPlug/wiki)
### Software Bugs & Roadmap Enhancements
* [MultiPlug Issues](https://github.com/British-Systems/MultiPlug/issues)

## Maintenance Tasks
While setup is simple, we encourage you to familiar yourself with maintenance tasks such as:
* Flashing a new [operating system image](Operating-System-Image) to the SD Card via a USB Memory Stick.
* [Backing up and Restoring Recipes](How-to-Back-Up-and-Restore-Recipe-Settings)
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
* [How to Wipe all Settings (Recipes) and Load Factory Defaults](How-to-Wipe-all-Settings-(Recipes)-and-Load-Factory-Defaults)

## Downloads
### Operating System
* [SMEMA Hermes Adaptor Operating System Image](Operating-System-Image)

### MultiPlug ECP
You can also download and sideload **updates** to the MultiPlug Edge Computing Platform

|  Nuget Package Information                                       |                                                                  |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| [MultiPlug.Core](https://www.nuget.org/packages/MultiPlug.Core/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Core/) |

### Extensions
You can also download here and sideload the following Extensions

| Extension Nuget Package Information |                                          |
| ----------------------------------- | ---------------------------------------- |
| [MultiPlug.Ext.Hermes](https://www.nuget.org/packages/MultiPlug.Ext.Hermes/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Hermes/) |
| [MultiPlug.Ext.RasPi.GPIO](https://www.nuget.org/packages/MultiPlug.Ext.RasPi.GPIO/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.RasPi.GPIO/) |
| [MultiPlug.Ext.RasPi.Config](https://www.nuget.org/packages/MultiPlug.Ext.RasPi.Config/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.RasPi.Config/) |
| [MultiPlug.Ext.SerialPort](https://www.nuget.org/packages/MultiPlug.Ext.SerialPort/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.SerialPort/) |
| [MultiPlug.Ext.Network.Sockets](https://www.nuget.org/packages/MultiPlug.Ext.Network.Sockets/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Network.Sockets/) |
| [MultiPlug.Ext.Hermes.Config](https://www.nuget.org/packages/MultiPlug.Ext.Hermes.Config/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Hermes.Config/) |
| [MultiPlug.Ext.HostAPd.Config](https://www.nuget.org/packages/MultiPlug.Ext.HostAPd.Config/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.HostAPd.Config/) |
| [MultiPlug.Ext.FileImporter](https://www.nuget.org/packages/MultiPlug.Ext.FileImporter/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.FileImporter/) |
| [MultiPlug.Ext.Recipe.File](https://www.nuget.org/packages/MultiPlug.Ext.Recipe.File/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Recipe.File/) |
| [MultiPlug.Ext.Nuget](https://www.nuget.org/packages/MultiPlug.Ext.Nuget/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Nuget/) |
| [MultiPlug.Ext.4IR.SOS](https://www.nuget.org/packages/MultiPlug.Ext.4IR.SOS/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.4IR.SOS/) |
| [MultiPlug.Ext.Thm.Default2016](https://www.nuget.org/packages/MultiPlug.Ext.Thm.Default2016/) | [Download](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Thm.Default2016/) |

#### Are my Extensions up to date?
[updates.multiplug.app](https://updates.multiplug.app/) allows you to upload your Recipe File and it will tell you which MultiPlug Extensions have new versions available to download. These can then be sideloaded in the normal way using `/settings/update/`.
* Recipe files can be downloaded from `/extensions/multiplug.ext.recipe.file/`

### Productivity Apps
MultiPlug Network discovery Apps:

* [For Microsoft Windows](https://windows.multiplug.app/)
* [For Android](https://play.google.com/store/apps/details?id=uk.britishsystems.multiplug)

### MultiPlug Edge Computing Platform (ECP)

If you want to create your own image, or install MultiPlug on a different computer:

* [For Microsoft Windows](https://github.com/British-Systems/MultiPlug/releases/latest/download/MultiPlug-2.2-install.exe)
* [For Linux](https://apt.multiplug.app/)

### More Support
We are always happy to support your installation and provide ongoing support. Do you have a software improvement suggestion? You can contact us on the following email:

![image](https://github.com/user-attachments/assets/b5738c8c-0570-40e7-ac09-0794ee52a54d)



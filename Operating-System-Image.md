## USB Memory Stick Imager
### Preparation
_The following tutorial is based on Microsoft Windows._

1. You will need a USB Memory Stick with at least 16GB of storage
2. Download the `Windows Imager program`: [imager_latest.exe](https://downloads.raspberrypi.org/imager/imager_latest.exe)
3. Download the `SMEMA Adaptor USB Imager file`: 
4. Warning: The USB Stick will be wiped of all data.
5. Run the `Windows Imager program`...
6. Operating System Option: select `Use custom`.
7. Navigate to the download location of the `SMEMA Adaptor USB Imager file`, click Open.
8. Storage Option: select the USB Memory Stick.
9. Click `Write`.
10. Once write is completed, remove, and reinsert the USB Memory Stick into your Windows PC, an `Boot` drive should appear in 'My Computer'.
11. Place the `smemahermesadaptor-X-X-X.img.gz` file (Found Below) in the `image` folder of the `Boot` drive of the USB Memory Stick.

### Conducting an Upgrade
1. Make sure the Adaptor is shutdown and powered off.
2. Unplug all SMEMA and Serial cables.
3. Insert the USB Memory Stick in a `Blue` USB socket of the Adaptor.
4. Connect the USB-C Power
5. **IF** a file is found in `/boot/image` **AND** a SD Card is found, the Status light will `Flash Green`.
6. **IF** no SD Card is found, the Status light will `Flash Red`, pressing the `Shut down` button will shut down the Adaptor, and complete once the status light `goes out`.
7. **IF** no file is found in`/boot/image`, the Status light will `Flash Red and Green`, pressing the `Shut down` button will shutdown the Adaptor, and complete once the status light `goes out`.
8. With the status light `Flashing Green`, press the `Shut down` button to start the upgrade to the SD Card.
9. The status light will turn to 'Steady Red'.
10. This can take around **10 minutes** to complete.
11. Once Complete the status light will turn to 'Steady Green'.
12. Disconnect the USB-C power only when when the status light `goes off`
13. Remove the USB Memory Stick.
14. Reconnect the USB-C power.

* 1 Beep: Unzipping Image.
* 2 Beeps: Saving Image to SD Card.
* 3 Beeps: Completed, shutting down.

## SMEMA Hermes Adaptor Operating System

The Latest SMEMA Hermes Adaptor Operating System is available to download below:

| Download                                                                                                              | Version | Size  | SHA256 File Hash |
| --------------------------------------------------------------------------------------------------------------------- | ------- | ----- | ----------------------------------------------------------------------------- |
| [smemahermesadaptor-1-0-1.img.gz](https://drive.google.com/file/d/1EPIca-cjx3BVf8u8xxLyRHYW8y8qIiIF/view?usp=sharing) | 1.0.1   | 742MB | 84570febaffa3995e4baeecfb017e9432185c92a305e090c240fcd62afbda9e6 |

* Place this file in the `image` folder of the `Boot` drive of the USB Memory Stick Imager, that was created above.

## Release Notes
### What's on the latest image?

| Item                          | Version |
| ----------------------------- | ------- |
| MultiPlug ECP                 | 2.2.76  |
| SMEMAAdaptor.deb              | 1.0.10  |
| SMEMAHAT.deb                  | 1.0.4   |
| wiringpi-latest.deb           | 2.52    |
| SYNC2UUID.deb                 | 1.0.5   |
| MultiPlug.Ext.Recipe.File     | 1.0.14  |
| MultiPlug.Ext.Thm.Default2016 | 1.0.24  |
| MultiPlug.Ext.Ports           | 1.0.10  |
| MultiPlug.Ext.RasPi.Config    | 1.0.10  |
| MultiPlug.Ext.RasPi.GPIO      | 1.0.13  |
| MultiPlug.Ext.MPLib           | 1.0.3   |
| MultiPlug.Ext.Hermes          | 1.0.5   |
| MultiPlug.Ext.Network.Sockets | 1.0.5   |
| MultiPlug.Ext.Nuget           | 1.0.1   |
| MultiPlug.Ext.HostAPd.Config  | 1.0.0   |



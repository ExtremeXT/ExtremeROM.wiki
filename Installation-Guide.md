# ExtremeROM Nexus Installation Guide


## Requirements:
* A Computer with the required [Samsung USB Drivers](https://developer.samsung.com/android-usb-driver)
* [Odin3 ](https://dl.extremerom.org/Odin3%20v3.14.1_3B_PatcheD.zip)
* [ADB Platform Tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)
* A copy of ExtremeROM Nexus for your device [Releases](https://github.com/ExtremeXT/ExtremeROM/releases)
* The phone itself (duh)
* A USB C cable with data support
* A functional brain

#

### In this guide the Galaxy S10 Series will be seperated from the Galaxy S20, Note20 and Galaxy S21 Series so that it is easier for the end user, if you would like to skip to your device use the sidebar located on the right or the links below

#

## Direct Links To Guides 

[Galaxy S10 Series (S10e, S10, S10+, S10 5G)](https://github.com/ExtremeXT/ExtremeROM/wiki/Installation-Guide#galaxy-s10-series-s10e-s10-s10-s10-5g)

[Galaxy S20/Note20 Series (S20, S20+, S20 Ultra, S20FE, Note20, Note20 Ultra)](https://github.com/ExtremeXT/ExtremeROM/wiki/Installation-Guide#galaxy-s20note20-series-s20-s20-s20-ultra-s20fe-note20-note20-ultra)

[Galaxy S21 Series (S21, S21+ S21 Ultra, S21FE)](https://github.com/ExtremeXT/ExtremeROM/wiki/Installation-Guide#galaxy-s21-series-s21-s21-s21-ultra-s21fe)

[Galaxy S22 Series (S22, S22+ S22 Ultra)](https://github.com/ExtremeXT/ExtremeROM/wiki/Installation-Guide#galaxy-s22-series-s22-s22-s22-ultra)

#

**⚠️ To complete this guide make sure you have your bootloader unlocked already, If you have not done so yet, you can with [This guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Bootloader-Unlock-Guide)**
#
Unfortunately you cannot dirty flash from other ports, although you can back up your data temporarily with [Samsung Smart Switch PC](https://apps.microsoft.com/detail/9nh4f7j77cpd?hl=ru-ru&gl=US) (This makes it like you never even erased it) 
#
# Galaxy S10 Series (S10e, S10, S10+, S10 5G)

## Restock your device
Firstly, Please flash the latest stock Bootloader (BL) and Modem (CP) on your device with Odin3.

💡 If you are unsure as to where you can get your stock firmware from, we recommend [Samfw](https://samfw.com).

⚠️ Make sure that your Odin looks like this with all the files in it (S23+ used here as an example, but it is the same throughout devices.)

⚠️ Be sure to flash the Odinpack for your device in the USERDATA slot

![An example of how you flash the TAR archives with Odin](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/odin-example3.jpg)

💡 Tip: to save time, turn off Auto Reboot in the options tab in Odin

Once Odin says `Pass` carry on to the next step

## Reboot to TWRP

On your device you should see its on the `Downloading...` screen (if you turned off auto reboot)

While the phone is still connected to the computer, hold the bixby button, power button and volume down button at the same time. After the screen goes black carry on holding bixby and power but instead of volume down hold volume up instead.

If you don't get into TWRP on your first try, turn it off and try again.

## Prepare for flashing

Now that you are in TWRP, navigate to the wipe button, then press format data.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Press format data](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/WipeFormatData.png) 

Type `yes` into the promt with the provided on-screen keyboard and press the tick button on the keyboard to reset.

![Type in yes](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/FormatData.png)

Go back to the TWRP home page and tap on wipe once again, then slide to factory reset.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Slide to factory reset](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Wipe.png)

Now go back to the TWRP home page once again, Press reboot then recovery.

![Tap on reboot](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Reboot.png)
![Reboot to recovery](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/RebootRecov.png)

## Repartitioning and cleaning 

Now that you're back in TWRP do the following steps 

Start off by going into Advanced --> ADB Sideload and swipe to start ADB Sideload 

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB sideload it should look like this

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, Plug your phone into the computer you're planning to use.

After that, Locate your downloaded platform tools and extract it.

Once you have extracted your platform tools go into the `platform-tools` directory

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the repartitioner zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)

After the repartitioner is complete, your device should reboot back to recovery.

Repeat these steps from [here](https://github.com/ExtremeXT/ExtremeROM/wiki/Installation-Guide#repartitioning-and-cleaning) again but with the cleaner file.

Once the cleaner is complete, you are ready to proceed to the next step.

## Installing the ROM 

Now that your device is properly partitioned for this ROM, we can now install the actual ROM itself!

This is pretty much the same as the repartitioning step but we don't have to flash an extra file.

Go into Advanced --> ADB Sideload and swipe to start ADB Sideload 

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB sideload it should look like this

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, Plug your phone into the computer you're planning to use.

After that, Locate your downloaded platform tools and extract it.

Once you have extracted your platform tools go into the `platform-tools` directory

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the ExtremeROM Nexus zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)

Once the zip is finished installing press "Reboot System" and you're good to go!

Now that you're done with installing, why not check out our play integrity fix guide so your device can achieve strong play integrity (this usually fixes some Google related bugs)

[Play Integrity Fix Guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Achieving-Strong-Play-Integrity)

#

# Galaxy S20/Note20 Series (S20, S20+, S20 Ultra, S20FE, Note20, Note20 Ultra)

## Restock your device
Firstly, Please flash the latest stock Bootloader (BL) and Modem (CP) on your device with Odin3.

💡 If you are unsure as to where you can get your stock firmware from, we recommend [Samfw](https://samfw.com).

⚠️ Make sure that your Odin looks like this with all the files in it (S23+ used here as an example, but it is the same throughout devices.)

⚠️ Be sure to flash the Odinpack for your device in the USERDATA slot

![An example of how you flash the TAR archives with Odin](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/odin-example3.jpg)

💡 Tip: to save time, turn off Auto Reboot in the options tab in Odin

Once Odin says `Pass` carry on to the next step

## Reboot to TWRP

On your device you should see its on the `Downloading...` screen (if you turned off auto reboot)

While the phone is still connected to the computer, hold the power button and volume down button at the same time until the screen goes black. After the screen goes black carry on holding power but instead of volume down hold volume up instead.

If you don't get into TWRP on your first try, turn it off and try again.

## Prepare for flashing

Now that you are in TWRP, navigate to the wipe button, then press format data.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Press format data](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/WipeFormatData.png) 

Type `yes` into the promt with the provided on-screen keyboard and press the tick button on the keyboard to reset.

![Type in yes](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/FormatData.png)

Go back to the TWRP home page and tap on wipe once again, then slide to factory reset.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Slide to factory reset](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Wipe.png)

Now go back to the TWRP home page once again, Press reboot then recovery.

![Tap on reboot](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Reboot.png)
![Reboot to recovery](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/RebootRecov.png)

## Installing the ROM 

Now that your device is properly reset and ready for this ROM, we can now install the actual ROM itself!

Start of by going into Advanced --> ADB Sideload and swipe to start ADB Sideload 

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB sideload it should look like this

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, Plug your phone into the computer you're planning to use.

After that, Locate your downloaded platform tools and extract it.

Once you have extracted your platform tools go into the `platform-tools` directory

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the ExtremeROM Nexus zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)

Once the zip is finished installing press "Reboot System" and you're good to go!

Now that you're done with installing, why not check out our play integrity fix guide so your device can achieve strong play integrity (this usually fixes some Google related bugs)

[Play Integrity Fix Guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Achieving-Strong-Play-Integrity)

#

# Galaxy S21 Series (S21, S21+ S21 Ultra, S21FE)

## Restock your device
Firstly, Please flash the latest stock Bootloader (BL) and Modem (CP) on your device with Odin3.

💡 If you are unsure as to where you can get your stock firmware from, we recommend [Samfw](https://samfw.com).

⚠️ Make sure that your Odin looks like this with all the files in it (S23+ used here as an example, but it is the same throughout devices.)

⚠️ Be sure to flash the Odinpack for your device in the USERDATA slot

![An example of how you flash the TAR archives with Odin](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/odin-example3.jpg)

💡 Tip: to save time, turn off Auto Reboot in the options tab in Odin

Once Odin says `Pass` carry on to the next step

## Reboot to TWRP

On your device you should see its on the `Downloading...` screen (if you turned off auto reboot)

While the phone is still connected to the computer, hold the power button and volume down button at the same time until the screen goes black. After the screen goes black carry on holding power but instead of volume down hold volume up instead.

If you don't get into TWRP on your first try, turn it off and try again.

## Prepare for flashing

Now that you are in TWRP, navigate to the wipe button, then press format data.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Press format data](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/WipeFormatData.png) 

Type `yes` into the promt with the provided on-screen keyboard and press the tick button on the keyboard to reset.

![Type in yes](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/FormatData.png)

Go back to the TWRP home page and tap on wipe once again, then slide to factory reset.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Slide to factory reset](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Wipe.png)

Now go back to the TWRP home page once again, Press reboot then recovery.

![Tap on reboot](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Reboot.png)
![Reboot to recovery](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/RebootRecov.png)

## Installing the ROM 

Now that your device is properly reset and ready for this ROM, we can now install the actual ROM itself!

Start of by going into Advanced --> ADB Sideload and swipe to start ADB Sideload 

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB sideload it should look like this

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, Plug your phone into the computer you're planning to use.

After that, Locate your downloaded platform tools and extract it.

Once you have extracted your platform tools go into the `platform-tools` directory

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the ExtremeROM Nexus zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)

Once the zip is finished installing press "Reboot System" and you're good to go!

Now that you're done with installing, why not check out our play integrity fix guide so your device can achieve strong play integrity (this usually fixes some Google related bugs)

[Play Integrity Fix Guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Achieving-Strong-Play-Integrity)

# Galaxy S22 Series (S22, S22+ S22 Ultra)

## Restock your device
Firstly, Please flash the latest stock Bootloader (BL) and Modem (CP) on your device with Odin3.

💡 If you are unsure as to where you can get your stock firmware from, we recommend [Samfw](https://samfw.com).

⚠️ Make sure that your Odin looks like this with all the files in it (S23+ used here as an example, but it is the same throughout devices.)

⚠️ Be sure to flash the Odinpack for your device in the USERDATA slot

![An example of how you flash the TAR archives with Odin](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/odin-example3.jpg)

💡 Tip: to save time, turn off Auto Reboot in the options tab in Odin

Once Odin says `Pass` carry on to the next step

## Reboot to TWRP

On your device you should see its on the `Downloading...` screen (if you turned off auto reboot)

While the phone is still connected to the computer, hold the power button and volume down button at the same time until the screen goes black. After the screen goes black carry on holding power but instead of volume down hold volume up instead.

If you don't get into TWRP on your first try, turn it off and try again.

## Prepare for flashing

Now that you are in TWRP, navigate to the wipe button, then press format data.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Press format data](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/WipeFormatData.png) 

Type `yes` into the promt with the provided on-screen keyboard and press the tick button on the keyboard to reset.

![Type in yes](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/FormatData.png)

Go back to the TWRP home page and tap on wipe once again, then slide to factory reset.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Slide to factory reset](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Wipe.png)

Now go back to the TWRP home page once again, Press reboot then recovery.

![Tap on reboot](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Reboot.png)
![Reboot to recovery](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/RebootRecov.png)

## Installing the ROM 

Now that your device is properly reset and ready for this ROM, we can now install the actual ROM itself!

Start of by going into Advanced --> ADB Sideload and swipe to start ADB Sideload 

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB sideload it should look like this

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, Plug your phone into the computer you're planning to use.

After that, Locate your downloaded platform tools and extract it.

Once you have extracted your platform tools go into the `platform-tools` directory

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the ExtremeROM Nexus zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)

Once the zip is finished installing press "Reboot System" and you're good to go!

Now that you're done with installing, why not check out our play integrity fix guide so your device can achieve strong play integrity (this usually fixes some Google related bugs)

[Play Integrity Fix Guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Achieving-Strong-Play-Integrity)

#

Written by @EndaDwagon and @osrott61 (no kang pls)

End of file :)
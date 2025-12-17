# How to get Strong Play Integrity.

## Recently, Google has been cracking down on Play Integrity fixes and banning keyboxes. Every now and then check with the integrity checker app if you meet 3 ticks still and if you don't just follow the guide again from [here](https://github.com/ExtremeXT/ExtremeROM/wiki/Achieving-Strong-Play-Integrity).

### This guide isn't just for ExtremeROM, it may work on others although this is the method we have tested and confirmed working on ExtremeROM.

### Requirements:
* The phone itself (duh)
* [The ReZygisk Module](https://github.com/PerformanC/ReZygisk/releases/) (Download the release zip)
* [The PlayIntegrityFork module](https://github.com/osm0sis/PlayIntegrityFork/releases)
* [The TrickyStore module](https://github.com/5ec1cff/TrickyStore/releases)
* [The TrickyAddon Module](https://github.com/KOWX712/Tricky-Addon-Update-Target-List/)


### In this guide you do NOT need a computer, this can be done entirely on the phone since ExtremeROM comes with KernelSU Next

To learn more about what play integrity values mean, check on the official android website [here](https://developer.android.com/google/play/integrity/verdicts#optional-device-labels).

#

# Lets get started!

By default, ExtremeROM only meets the basic integrity requirements. But if you are having issues with integrity, follow this guide

## Download the requirements

Firstly, download the required modules listed above from their respective Github release pages.

Once you have all the requirements downloaded, follow onto the next step

#

## Installing all the modules

Now that all of your modules are downloaded, open the KernelSU Next app that comes bundled with ExtremeROM

Once you have it opened, navigate to the "Module" tab on the bottom of the screen and tap install

Now go to the folder you downloaded the modules to and install them in the order they are in the list

💡 While installing modules, theres no need to reboot until the last one. Just go back with the back gesture/button and install the others.

⚠️ Do not panic if after the reboot there is no Tricky Addon module in your module list, all it does is give a user friendly gui to the Tricky Store module

#

## Configuring the modules

Now that all of the modules are installed, lets start configuring them!

Firstly, open the KernelSU Next app again and go to the module tab again.

Now that you're back on the module tab look for the `Play Integrity Fork` module and press the `Action` button.

Once the script has finished, press the close button.

Now look for the `Tricky Store` module and press the `Open` button on it`

Once the `Tricky Addon` menu is up press the hamburger menu in the top right corner (the 3 lines)

Tap `Select All`, `Deselect Unnecessary` and `Set Valid Keybox`

Once you have done those go back into the hamburger menu and select `Set Security Patch` then in the menu that appears `Get Security Patch Date`

Once it has fetched the info press the save button to close the dialog box.

Now press the `Save` button in the bottom middle of the `Tricky Addon` menu and we're done!

#

## Checking to see if everything worked

To check if you have done everything correctly, download the [Play Integrity API Checker](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck&hl=en_us) app from google play and press the `CHECK` button in the app

If everything went well, all 3 should turn green with ticks!
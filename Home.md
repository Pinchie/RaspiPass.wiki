# RaspiPass - Homepass Software for the Raspberry Pi 3

## About RaspiPass

RaspiPass is a means of accessing [StreetPass Relay](http://en-americas-support.nintendo.com/app/answers/detail/a_id/709/~/streetpass-relay-overview) points from your home, allowing you to send and receive StreetPass hits all over the world. It uses a method commonly known as *Homepass* to emulate an existing StreetPass Relay access point, and exchange hits with Nintendo's servers.

## Features

* Simple setup using only a Raspberry Pi 3 and its onboard hardware
* Activates automatically based on user-configurable random timings
* Configuration via web front-end
* Firewall configuration to only allow traffic necessary for StreetPass Relay

## Installation

1. Download the latest zipped image from Dropbox (link on right)
2. Download Win32 Disk Imager and/or 7-Zip if required
3. Extract the .img file from the zipped image file
4. Insert a Micro-SD card 2Gb or larger
5. Open Win32 Disk Imager
6. Click the "Open" icon and select the .img file extracted in step 3
7. Select your Micro-SD's drive letter from the drop-down
8. Click the "Write" button to write the image to the selected drive
9. Once complete, close Win32 Disk Imager and safely eject your Micro-SD
10. Insert the Micro-SD card into your powered-down Raspberry Pi 3 and turn on
11. Allow the device to boot up (first boot may take a little while as it does some storage fiddling)
12. Open [http://raspipass/](http://raspipass/) to access the Web GUI and adjust settings as desired

From here the device should run automatically. You can force the script to start or stop using the buttons under the Administration tab in the Web GUI.

## To-Do List
* Installation script to set up users & directories
    * This will allow downloading of git repo and installation without having to download RaspiPass image
    * Will need to install necessary packages (eg macchanger, hostapd, randomize-lines, apache2, php)
    * Will need to create raspi user
    * Will need to create /raspipass and /raspi_secure directories and set permissions
    * Will need to set raspi and www-data users as sudoers
    * Will need to then run copy_to_sysdirs.sh script and direct user to open Web UI
* Timezone/locale adjustment
    * Can't be done using wifi locale due to countries that span multiple timezones.
    * Can it be done as a headless command?
    * Can the wifi region then be inferred?
* Reset to defaults option on configuration tab - use US as default?
* Track previously-used MAC addresses to reduce chance of repeating the same AP within Nintendo's time limit 
* apt-get upgrade method from web frontend
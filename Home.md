![](http://i.imgur.com/J2qxUOz.png)
# Homepass Software for the Raspberry Pi 3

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

From here the device should run automatically. You can force the script to start, or shut down the device by using the buttons under the "Admin Tasks" tab in the Web GUI.
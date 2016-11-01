# RaspiPass - Homepass Software for the Raspberry Pi 3

## About RaspiPass

RaspiPass is a means of accessing [StreetPass Relay](http://en-americas-support.nintendo.com/app/answers/detail/a_id/709/~/streetpass-relay-overview) points from your home, allowing you to send and receive StreetPass hits all over the world. It uses a method commonly known as *Homepass* to emulate an existing StreetPass Relay access point, and exchange hits with Nintendo's servers.

## Features

* Simple setup using only a Raspberry Pi 3 and its onboard hardware
* Activates automatically based on user-configurable random timings
* Configuration via web front-end
* Firewall configuration to only allow traffic necessary for StreetPass Relay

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
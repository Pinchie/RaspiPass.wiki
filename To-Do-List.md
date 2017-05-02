## Web GUI-only
* Make the webpage prettier
* Create documentation for CSS definitions
* Add changelog reading to update page (array already read in version file - print lines into a pretty box)
* Add some descriptive info to update page
* Allow updating from different branches?
* Refresh button on log viewer page
* Add a nice "Processing...." screen for executed WebGUI scripts, eg config saving, updating, starting AP. Should delay for a few seconds, then force a hard redirect back to index.php
* Reset to defaults option on configuration tab - use US as default? Use existing /git/scripts/set_defaults.sh script?

## Code-side
* Update task should switch to master before proceeding, and should warn of this!
* Improvements to update script

## Haven't figured out yet (could use a hand)
* Installation script to set up users & directories
    * This will allow downloading of git repo and installation without having to download RaspiPass image
    * Will need to install necessary packages (eg macchanger, hostapd, randomize-lines, apache2, php)
    * Will need to create raspi user
    * Will need to create /raspipass and /raspi_secure directories and set permissions
    * Will need to set raspi and www-data users as sudoers
    * Will need to then run copy_to_sysdirs.sh script and direct user to open Web UI
* Track previously-used MAC addresses to reduce chance of repeating the same AP within Nintendo's time limit 
* apt-get upgrade method from web frontend
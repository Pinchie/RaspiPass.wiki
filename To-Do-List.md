## Web GUI-only
* Make the webpage prettier
* Create documentation for CSS definitions
* Re-order html directory with subdirectories?
* Add changelog reading to update page (array already read in version file - print lines into a pretty box)
* Add some descriptive info to update page
* Allow updating from different branches?
* Refresh button on log viewer page
* Add a nice "Processing...." screen for executed WebGUI scripts, eg config saving, updating, starting AP. Should delay for a few seconds, then force a hard redirect back to index.php
* Add a force update page (linked from admin tasks, or perhaps a hidden function?)
* Reset to defaults option on configuration tab - use US as default? Use existing /git/scripts/set_defaults.sh script?

## Code-side
* Update task should switch to master before proceeding, and should warn of this!
* csv list of files and their numeric permisioned, for use by copy_to_sysdirs.sh instead of being manually set file-by-file within the script - as new non-GUI files come in it's getting harder to keep track of these mid-script. There aren't too many now, but that's even more reason to do it now. While loop w/IFS should handle this - save in /git/scripts as it's not required by any actual RaspiPass process
* ~~Ability to use varying SSIDs (csv list of MAC,SSID) - requires generation of hostapd on run~~ (accidentally released 0.7.2 - still in testing on working tree)
* ~~Placement of dynamic files (incl. logs and hostapd config) in memory space instead of SD~~ (in testing on working tree)
* ~~Versioning system & update check from web GUI (in progress)~~ (released 0.7.2 in early form)
* Improvements to update script

## Haven't figured out yet (could use a hand)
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
* Track previously-used MAC addresses to reduce chance of repeating the same AP within Nintendo's time limit 
* apt-get upgrade method from web frontend
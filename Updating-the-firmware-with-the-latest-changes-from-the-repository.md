To fetch changes from the main git repository of ftcommunity-TXT, you have to update your local copy of the repository and then rebuilt the firmware package. (This will be a lot quicker than the initial build, as only the changes will be downloaded and only changed parts will be recompiled).
## Updating the local clone of the git-repository
Change to the directory with the local copy of the repository, then download and integrate the changes:  
``````````cd ~/ftcommunity-TXT``````````  
``````````git pull``````````
## Re-building the ftcommunity-TXT-firmware
``````````make fischertechnik_TXT_defconfig  ``````````  
``````````make  ``````````

* <s>Add a "Screen Shot" feature to the web-Interface.</s>
    * <s>add a corresponding button to the WebIF</s>
    * name screenshots by date, time and ideally currently running app (NetInfo_2016-03-22_13-44.png)
    * add a gallery page to the webIF

    <s>General infos on how to take a screenshot are available here (in German):  
    https://forum.ftcommunity.de/viewtopic.php?f=8&t=2944&p=19591&hilit=screenshot#p19591</s>

    <s>It's actually even easier as there's a Tool named "fbgrab" already installed on the TXT.</s>

    Main feature implemented

* Provide a (Windows)-Tool to set up the ftc-TXT-Firmware
    * Update the TXT Bootloader
    * Partition and format an SD-card and install a pre-built ftc-TXT-Firmware on it  
         Include option to restore SD-card to default (one partition, FAT32/vFAT-Formatted)
    * Pre-configure the TXT for use in the local WiFi-Network

* <s>Establish an "app store" / repository for apps developed by users</s> done
    * could be accessible from the TXT-WebIF as an additional option to install new apps (in addition to the currently available file upload-option)
    * <s>An initial approach would be to store the app-zips on github together with one file containing a small description of each. This would then read from the TXT and presented to the user for app selection. But before we need a significant amount of apps. An app store for 3 apps doesn't make much sense ...</s> done
    * Per set/model selection would be great so you could easily find and install app matching your current model. E.g. an app tagged with "516186;Pinball" would show up if you've built the Pinball from the "ROBO TX ElectroPneumatic" set. 
    * Change the order of information displayed in the app-info-pages: Description should go first, then the author, then the category, then the rest. 

* Initialize USB-RNDIS-Gadget in a way that makes windows automatically install the correct default RNDIS driver. Cf. https://github.com/ftCommunity/ftcommunity-TXT/issues/8 for the discussion and see the reference to "solution 2" there 

* Use the USB-Cam to update configuration
    * Let it recognize the QR-Code shown by Fritz!Boxes to setup the WiFi connection
    * Let it download the corresponding app for a model - the URL could be encoded in a QR-Code 
    * <s>Give models commands by showing them a QR-Code saying "turn right" or "move 1 meter"</s>

    <s>Buildroot has support for the [zbar](http://zbar.sourceforge.net/) which in turn seems to provide python bindings. So everything needed is there.</s>

    Basic QR code support and demo app implemented.

* Structure / Improve the appearance of the WebIF
    * I would suggest 3 sections: "Apps on your TXT" / "Configure your TXT" / "Tools" / "Info"
        * "Apps" could contain the present list + (un)-install options
        * "Configure" could contain Bluetooth / WiFi / ... Setup
        * "Tools" could contain the Screnshot-Tool [plus the gallery ;)] and something like RoboPro's Interface-Test-Dialog mirroring inputs and allowing switching of the outputs
        * "Info" could display the License Texts, Version Information and the like
    * WebIF could be AJAXed so it will be updated if an app is terminated on the TXT
    * If an App is running and the Website of another app is opened: instead of just showing that another app is running so the current one cannot be started, also offer an option to terminate the currently running app and to start the selected app.
    * The green backdrop indicating running apps currently ends at the border of the icon. Adding some more green padding around text and icon would make it look better imho

* Allow configuration of launcher
    * individual sorting of apps (independently of name - so for example WeDo-Users could bring the corresponding app to the first page of the launcher) - I'm not sure yet how to implement this. My first idea was to add a "sort_criterion" entry to the manifest; however, individual reordering of the apps (manually or via WebIF) would then require writing to the manifest by the user/WebIF. This seems odd to me as the manifest is part of the program package and should imho not be used for configuration of the launcher. Separate "DB" to store the app-order?
    * Allow selection/configuration of app-category to be shown on startup (instead of "All" as is currently the case)

* Prepare for growing population of apps
    * What happens if the list of categories is longer than the screen in the launcher?
    * How can the app store be structured if there are (many) more apps? There should be an option to sort and slect apps by category, maybe even a search option

* Scratch, Snap or similar
    * There are several web based graphical programming systems like SNAP! or Scratch. Running these on the TXT would allow to program and control the TXT from any device with a sufficiently powerful web browser.

* App wish list
    * Simple interactive python app. A small text editor like app that allows the user to write a python program directly on the TXT (preferrably using a bluetooth keyboard) and which the user can then just run directly on the device by clicking on a "run" icon.

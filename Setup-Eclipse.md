Setting up a Maven multiple-project hierarchy is not difficult. All it takes are 6 easy steps:


 1. Download and install the [Eclipse](https://www.eclipse.org/downloads/)-IDE (integrated development environment), if you don't have already. You can use the standard edition.

 2. Download and unzip the newest [spatial.election](https://github.com/a-d/spatial.election/archive/master.zip) files.

 3. Start Eclipse.
    ![eclipse](http://i.imgur.com/GMXSI1f.png)

 4. Check whether M2E is installed. It's a plugin for eclipse, providing Maven features. Go to **Help** -> **Install New Software**.
    Enter the site "**M2E - !http://download.eclipse.org/technology/m2e/releases**".
    Install "Maven Integration for Eclipse" if it is not yet installed. Restart Eclipse if necessary.

    ![eclipse m2e](http://i.imgur.com/nO8HPxH.png)

 5. Import the _spatial.election_ project, by using **File** -> **Import**, check "Existing Maven Projects".
    ![eclipse import file](http://i.imgur.com/OozCHLd.png)

 6. Enter the path to your unziped _spatial.election_ files. Check all projects and skip through the following _Import_ dialogs.
    ![eclipse import check](http://i.imgur.com/vBZ4xNA.png)

***

Congratulation, you've did it! Now you are ready to use the _spatial.election_ software with source code. You can alter the code, as well as build and run the application. If you already have [[Setup the PostgreSQL server|Setup-PostgreSQL]] you can go on learning how to [[use the software|Running]].

![eclipse ready](http://i.imgur.com/EeGnXjg.png)

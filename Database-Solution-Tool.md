[Return to Create DB Solution](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Create-NuGet-DB-Solution)
## Database Solution Tool Setup

**Preparation by System Developer**

A template is provided for a PowerShell script to set up Database Solution. A [script based on the template](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Database-Solution-Tool_Configuration) needs to be put on the Intranet for developers to download.

**Installation by Application Developer**

* Create a work folder, say `DB Solution Setup` in your Documents folder. I will refer to this as the _tools folder_
* Change to the _tools folder_, and copy its path
* Download load the setup script to the _tools folder_
    ![Save the setup script](http://portal/Technology/Wiki%20Images/nCI/NuGet%20DB%20Save%20DB%20Solution%20tool%20install%20script.PNG)
* Execute the script
* The _tools folder_ should look like this:
    -VSTS Setup`
        +PackageTools`
        +PowerShell`
        DbTemplate.xml`
        New-CiDbProject.ps1`
        NuGetDbToolsInstall.ps1`

    + Open **Windows PowerShell**
    + Navigate to the _tools folder_
    + Execute the script
        ![Execute the script](http://portal/Technology/Wiki%20Images/nCI/NuGet%20DB%20Execute%20DB%20Solution%20tool%20install%20script.PNG)



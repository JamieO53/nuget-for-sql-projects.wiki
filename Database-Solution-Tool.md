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

The _tools folder_ should look like this:
![Tool installed](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/NuGet%20DB%20Installed%20DB%20Solution%20tool%20install%20script.PNG)

**Creating a new Database Solution**

In this example, we are going to create the `Batch` solution with database `Batching` and a single dependency `BackOfficeStateManager.StateManager`. Our solutions all live in the `C:\Dev` folder.

* Navigate to the _tools folder_
* Copy DbTemplate.xml as Batch.xml
* Open Batch.xml in an editor

We start with:

```xml
<dbSolution>
    <parameters>
        <location>C:\\Dev</location>
        <name>FredSys</name>
    </parameters>
    <databases>
        <database dbName="Fred"/>
    </databases>
    <dependencies>
        <dependency id="LucySys.Lucy"/>
    </dependencies>
</dbSolution>
```

which we change to:

```xml
<dbSolution>
    <parameters>
        <location>C:\\Dev</location>
        <name>Batch</name>
    </parameters>
    <databases>
        <database dbName="Batching"/>
    </databases>
    <dependencies>
        <dependency id="BackOfficeAudit.Logging"/>
    </dependencies>
</dbSolution>
```

* Save Batch.xml
* Ensure that `C:Dev\Batch` does not exist. Delete or rename it before proceeding 
* Open a PowerShell console in the _tools folder_ and execute New-CiDbProject 

```PowerShell
.\New-CiDbProject.ps1 .\Batch.xml
```

The new solution is in `C:Dev\Batch`


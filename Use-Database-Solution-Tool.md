[Return to Create DB Solution](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Create-NuGet-DB-Solution)
## Use Database Solution Tool

**Creating a new Database Solution**

In this example, we are going to create the `Batch` solution with database `Batching` and a single dependency `BackOfficeStateManager.StateManager`. Our solutions all live in the `C:\Dev` folder.

* Navigate to the _[tools folder](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Database-Solution-Tool)_
* Copy DbTemplate.xml as Batch.xml
* Open Batch.xml in an editor

We start with:

```xml
<dbSolution>
    <parameters>
        <location>C:\Dev</location>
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
        <location>C:\Dev</location>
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


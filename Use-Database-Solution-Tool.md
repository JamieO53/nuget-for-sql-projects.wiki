[Return to Create DB Solution](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Create-NuGet-DB-Solution)
## Use Database Solution Tool

**Creating a new Database Solution**

In this example, we are going to create the `NewSys` solution with database `NewDB` and a single dependency `DepSys.DepDB`. Our solutions all live in the `C:\Dev` folder.

* Navigate to the _[tools folder](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Database-Solution-Tool)_
* Copy DbTemplate.xml as NewSys.xml
* Open NewSys.xml in an editor

We start with:

```xml
<dbSolution>
    <parameters>
        <location>C:\Dev</location>
        <name>SampleSolution</name>
    </parameters>
    <databases>
        <database dbName="SampleDB"/>
    </databases>
    <dependencies>
        <dependency id="RootSolution.RootDB"/>
    </dependencies>
</dbSolution>
```

which we change to:

```xml
<dbSolution>
    <parameters>
        <location>C:\Dev</location>
        <name>NewSys</name>
    </parameters>
    <databases>
        <database dbName="NewDB"/>
    </databases>
    <dependencies>
        <dependency id="DepSys.DepDB"/>
    </dependencies>
</dbSolution>
```

* Save NewSys.xml
* Ensure that `C:Dev\NewSys` does not exist. Delete or rename it before proceeding 
* Open a PowerShell console in the _tools folder_ and execute New-CiDbProject 

```PowerShell
.\New-CiDbProject.ps1 .\NewSys.xml
```

The new solution is in `C:\Dev\NewSys`

![The new solution folder](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/NuGet%20DB%20solution%20folder.PNG)
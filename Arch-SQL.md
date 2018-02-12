[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - SQL Solutions

A SQL Solution consists of

* One or more SQL Server projects
* A dummy .NET Standard C# project for NuGet dependencies on other SQL solutions
* A .nuspec file containing the settings for creating NuGet packages
* PowerShell scripts to make the NuGet packaging work
    + The PackageTools folder

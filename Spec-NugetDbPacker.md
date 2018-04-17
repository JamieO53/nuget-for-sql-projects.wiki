[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## NugetDbPacker code specifics

### Purpose

This module contains SQL NuGet packaging and publication functionality

The module and its dependencies together with the contents of the PackageTools and PackageTools.Db solution folders are packaged in the NugetDbPacker NuGet package. The package is referenced by all Database solutions using this framework.

The Publish-DbProjects.ps1 script uses the module's functionality to package the Database solution's databases into NuGet packages and pushes them to the local NuGet server.


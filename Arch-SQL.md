[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - SQL Solutions

A SQL Solution consists of

* One or more SQL Server projects
* A dummy .NET Standard C# project for NuGet dependencies on other SQL solutions
* A .nuspec file containing the settings for creating NuGet packages
* PowerShell scripts to make the NuGet packaging work
    + The PackageTools folder

        Utility scripts. They are organized as a .cmd script and a corresponding .ps1 script, or simply as a .ps1 script for the pre-build and post-build event handlers.
        - Bootstrap.cmd

            Gets the latest PackageTools and PowerShell modules from the local NuGet server.
        - GetPackageContent.cmd

            Gets the dependencies as specified in the Pkg dummy project from the local NuGet server. It copies the content folders and files to solution folder, specifically the Database dacpac packages and CLR libraries.
    + The PowerShell folder

        PS modules with functions used by the utility scripts

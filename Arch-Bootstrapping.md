[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - Bootstrapping

This section describes the bootstrapping process that sets up a developer machine for creating new NuGet SQL solutions.

The process needs to be customized for each organization, specifically the configuration specifying the local NuGet server location and API password, and the template user documentation.

The idea is that the bootstrapping package is customized and placed on the local NuGet server. The customized documentation guides the developer when installing the tool, and when creating new SQL solutions.

An organization can choose to push packages to the local server only from build servers. That is achieved by not including the API password in the developer configuration, and manually setting it on the build servers.

The bootstrapper template is found at `https://github.com/JamieO53/nuget-for-sql-projects/tree/master/NugetDbTools/DbSolutionBuilder/PackageTools.Builder.Db`. The `NuGetDbToolsInstall.Template.ps1` file needs to be copied as `NuGetDbToolsInstall.ps1.txt` and edited:

```PowerShell
param (
    [string]$path='.'
)
$nugetSource = '<<<<URI of local NuGet server>>>>'
$nugetApiKey = '<<<<ApiKey of local NuGet server>>>>'
$contentFolder = '<<<<Subfolder in solution and projects with content to be included in the NuGet package>>>>'
$nugetPushSource = '<<<<URI of local NuGet server for pushed packages (optional)>>>>'
$defaultLocation = '<<<<Default solution location on developer PC>>>>'
$sampleSolutionName = '<<<<An example solution name>>>>'
$sampleDatabaseName = '<<<<An example database name>>>>'
$sampleDependencyId = '<<<<An example database reference in the form solutionName.databaseName>>>>'

function Set-NuGetConfig {
```

The result will be something like this:

```PowerShell
param (
    [string]$path='.'
)
$nugetSource = 'http://localNuget:808/NugetServer/nuget'
$nugetSource = 'http://localNuget:808/NugetServer/api/v2/package'
$nugetApiKey = 'tOPsECRET'
$defaultLocation = 'C:\Dev'
$sampleSolutionName = 'SampleSolution'
$sampleDatabaseName = 'SampleDB'
$sampleDependencyId = 'RootSolution.RootDB'

function Set-NuGetConfig {
```

The $nugetSource and $nugetPushSource values are taken from the default page of the local NuGet server:

![NuGet private repository](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/NuGet-Private-Repository.png)

The $nugetPushSource URL is optional as the $nugetPush URL will work by default.

Save the resulting file on your intranet with download instructions, something like this:

![Download DB Project Tools](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/Install%20DB%20Proj%20Tools.png)

The `.txt` extension was added because the script (.ps1) file download was disallowed by the web server.

The first link is to the [Arch-SQL](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Arch-SQL) page in this wiki. Continue with instructions to execute the script:

![Execute script to install tools](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/Wiki/Images/Install%20DB%20Proj%20Tools%20exec.png)
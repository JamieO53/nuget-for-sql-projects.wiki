[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - Bootstrapping

This section describes the bootstrapping process that sets up a developer machine for creating new NuGet SQL solutions.

The process needs to be customized for each organization, specifically the configuration specifying the local NuGet server location and API password, and the template user documentation.

The idea is that the bootstrapping package is customized and placed on the local NuGet server. The customized documentation guides the developer when installing the tool, and when creating new SQL solutions.

An organization can choose to push packages to the local server only from build servers. That is achieved by not including the API password in the developer configuration, and manually setting it on the build servers.

The template is found at `https://github.com/JamieO53/nuget-for-sql-projects/tree/master/NugetDbTools/PackageTools.Builder.Db`
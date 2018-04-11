[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Solution code specifics

### Projects

* [NugetShared](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-NugetShared)

    Utility functions for manipulating XML documents, VS solution and project files, NuGet packages and git repositories

* [NuGetSharedPacker](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-NuGetSharedPacker)

    Utility functions for creating NuGet packages

* [NuGetProjectPacker](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-NugetProjectPacker)

    Create NuGet packages for standard VS projects

* [NugetDbPacker](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-NugetDbPacker)

    Create NuGet packages for VS SQL Server projects

### Solution Items

* [NugetDbPackerDb](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-NugetDbPackerDB)

    An anchor DB Solution providing a change log for applying changes in pre- and post-deployment scripts depending on context. A reference to this database project is included in new database projects by default.

* Package Tools folders

    These folders contain files to be included in the _PackageTools_ folder in the NuGet packages.

    _PackageTools_ contains common files to be included in all packages

    _PackageTools.<app> contains files specific to the package identified by <app>. The <app> extension is _Db_, _Project_ or _Builder.DB_. The extension is specified in the project's Package.ps1 script.
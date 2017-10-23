[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## DbSolutionBuilder code specifics

### Purpose

This module contains functionality for creating new DbSolutions

### Parameters

**Database Project Types**

- Base

    This introduces a physical database. It or its extensions will be deployed to SQL Server.

- Extension

    This extends a physical database, either a Base database or another Extension.

- Feature

    This defines a feature that can be added to a physical database.

- Test

    This introduces a test database. It will be used to test Features.

- Test Extension

    This extends a Base or Extension database. It will have additional test objects, such as test setup procedures.

Test and Test Extension databases will not be pushed to the local NuGet server.

** Database Project Names**

All projects have a two part name, the first part being the solution name. For Base projects, the second part is the name of the Base database. For Extension projects, it is the name of the Base database being extended. For Feature projects it is the feature name. Test and Test Extension databases have arbitrary names.

**NuGet** packages created from Base, Extension of Feature projects will have the project name followed by the version number.
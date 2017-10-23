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

    This introduces a test database. It will be used to test Features, and will not be deployed.

- Test Extension

    This extends a Base, Extension, Test or Test Extension database. It will be used to test Features, and will not be deployed.

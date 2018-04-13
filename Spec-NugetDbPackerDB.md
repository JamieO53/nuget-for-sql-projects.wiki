[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)

[Return to solution](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Spec-Solution)
## NugetDbPackerDb code specifics

This is an anchor DB Solution providing common functionality available to all DB solutions. A reference to this database project is included in new database projects by default.

**[DdpChangeLog](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/NugetDbTools/NugetDbPackerDb/NugetDbPackerDb.Root/Scripts/Tables/dbo.NdpChangeLog.sql) table**

This table can be used for recording significant events in the pre-deployment and post-deployment scripts, for example re-encrypting a table when changing the encryption algorithm.

**[AddNdpChangeLog](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/NugetDbTools/NugetDbPackerDb/NugetDbPackerDb.Root/Scripts/Routines/dbo.AddNdpChangeLog.sql) procedure**

This procedure logs an event. The Project/Log message must be unique.

```SQL
EXEC dbo.AddNdpChangeLog
    @ndpChangeProject = 'MyProject',
    @ndpChangeLog = 'Table re-encrypted'
```
**[MapNdpChangeLog](https://github.com/JamieO53/nuget-for-sql-projects/blob/master/NugetDbTools/NugetDbPackerDb/NugetDbPackerDb.Root/Scripts/Routines/dbo.MapNdpChangeLog.sql) function**

This function tests for an event.

```SQL
IF dbo.MapNdpChangeLog('MyProject', 'Table re-encrypted') IS NULL
BEGIN
    ...
    EXEC dbo.AddNdpChangeLog
        @ndpChangeProject = 'MyProject',
        @ndpChangeLog = 'Table re-encrypted'
END
```

[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - Configuration

The configuration file contains the location and API key of the local NuGet server.

It is located at `%AppData%\JamieO53\NugetDbTools\NugetDbTools.config` or `$env:APPDATA\JamieO53\NugetDbTools\NugetDbTools.config`.

```XML
<?xml version="1.0"?>
<configuration>
    <nugetLocalServer>
        <add key="ApiKey" value="nugetApiKey"/>
        <add key="Source" value="http://localServer:808/NugetServer/nuget"/>
    </nugetLocalServer>
</configuration>
```


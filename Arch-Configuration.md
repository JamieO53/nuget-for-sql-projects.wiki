[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)
## Architecture - Configuration

The configuration file contains the location and API key of the local NuGet server.

It is located at `%AppData%\JamieO53\NugetDbTools\NugetDbTools.config` or `$env:APPDATA\JamieO53\NugetDbTools\NugetDbTools.config`.

The configuration will look something like this:

```XML
<?xml version="1.0"?>
<configuration>
    <nugetLocalServer>
        <add key="ApiKey" value="nugetApiKey"/>
        <add key="Source" value="http://localServer:808/NugetServer/nuget"/>
    </nugetLocalServer>
</configuration>
```

Here `http://localServer:808/NugetServer/nuget` is the URL of the local NuGet server, and `nugetApiKey` should be replaced by the local server's update password.

If the `ApiKey` line is missing then the developer will not be able to push the NuGet packages to the server. The packages will still be created for testing.

The Source URL can be replaced with a share or local URI:

```XML
        <add key="Source" value="\\localServer\nuget"/>
```

or

```XML
        <add key="Source" value="c:\Temp\nuget"/>
```


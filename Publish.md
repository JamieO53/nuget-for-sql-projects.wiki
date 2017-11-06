[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)

## Publish a project to the local NuGet server

### NuGet and SQL template projects

First ensure that all the unit tests have passed, and that all the changes have been committed and synced with the server.

The projects are to be published in the following order:

1. NuGetShared
1. NuGetDbPacker
1. DbSolutionBuilder
1. Template.DB

For each project, edit `Package.nuspec` as required:

	<?xml version="1.0"?>
	<package >
	  <metadata>
		<id>DbSolutionBuilder</id>
		<version>0.1.30</version>
		<authors>joglethorpe</authors>
		<owners>Ecentric Payment Systems</owners>
		<projectUrl>https://github.com/JamieO53/nuget-for-sql-projects</projectUrl>
		<requireLicenseAcceptance>false</requireLicenseAcceptance>
		<description>Migration utility creating a SQL project</description>
		<releaseNotes>Initial release</releaseNotes>
		<copyright>Copyright 2017</copyright>
		<tags>DbSolutionBuilder CI Migration</tags>
		<dependencies>
		  <dependency id="NuGetShared" version="0.1.30"/>
		</dependencies>
	  </metadata>
	  <files>
		<file src="content\PowerShell\*" target="PowerShell" />
	  </files>
	</package>

Typically only the major and minor version numbers (0 and 1 in `<version>0.1.30</version>`), the descriptions and the copyright will need to be changed. The build number (30 in this example) is automatically updated from source control, and the version of NuGetShared is also updated to the most recent version. These changes are not committed automatically. Save the changes.

Execute the `Package.ps1` script for each project in the order specified above. This script is in each PowerShell project folder, and in the the `Template.DB` solution folder.
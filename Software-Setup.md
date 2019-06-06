[Return to Developer Setup page](https://github.com/JamieO53/nuget-for-sql-projects/wiki/Developer-Setup)
## Software Setup

- Visual Studio 2017

    Visual Studio 2017 works differently from older versions in several significant ways, in particular how project metadata is stored, and now NuGet packages work. Supporting previous versions would complicate this project. It is available for download [here](https://www.visualstudio.com/downloads/).

- Visual Studio Extensions

    + PowerShell Tools

        PowerShell projects are used to structure the project tools.

    + SQL Server Data Tools (SSDT)

        That is what this project is all about. They can be downloaded [here](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt).

- PowerShell 5.1

    This comes standard with Windows 10. On older versions of Windows it can be upgraded by installing [Windows Management Framework (WMF) 5.2](https://www.microsoft.com/en-us/download/details.aspx?id=54616).

    The Powershell Execution Policy must be set to allow local scripts to run. The following must be done for both **Windows PowerShell** and **Windows PowerShell (x86)**. The latter because Visual Studio is a 32-bit application.

    + Open the PowerShell console as Administrator
    + Execute `Get-ExecutionPolicy`
        * If it is _Restricted_ or _AllSigned_, Execute `Set-ExecutionPolicy RemoteSigned`

    If your company's policy does not allow this, you will need to sign the executable scripts yourself.

- Pester

    Windows comes with Pester 3.4.0 or older installed. To install the latest version check [here](https://github.com/pester/Pester/wiki/Installation-and-Update).

    All versions of Pester can be uninstalled with [this script](https://gist.github.com/nohwnd/5c07fe62c861ee563f69c9ee1f7c9688)

- GitHub
    + Git
        Install [Git for Windows](https://git-scm.com/download/win)
    + GitHub
        Install [GitHub desktop](https://desktop.github.com/)
    + TortoiseGit
        Install [TortoiseGit](https://tortoisegit.org/download/)

- Unit Testing
    + [NUnit HTML Report Generator](https://github.com/JatechUK/NUnit-HTML-Report-Generator)

        Clone this project and after building it, add the location of NUnitHTMLReportGenerator.exe to the system path.
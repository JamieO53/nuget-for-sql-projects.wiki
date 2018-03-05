[Return to Home page](https://github.com/JamieO53/nuget-for-sql-projects/wiki)

## Things still to be done

- Configuration

    The application needs to handle a missing API key smoothly: the developer is not allowed to push new NuGet packages to the local NuGet server if the key is not specified.

- Parameterized creation of new SQL projects

    There is a template for NuGettable SQL project solutions. There is a lot of tedious stuff to be done when setting up such a project, much of which can be automated. I envisage the use of an XML configuration. This is a simplified version of the configuration used by us in our legacy CI process which contains a lot of irrelevant stuff.

- Installer

    An installer for developers who will not be working on this project.

    There is design work to be done to decide exactly how this is to be achieved. Some issues are:

    + Configuration
        * An existing configuration must not be overridden
        * The user needs the opportunity to specify the local NuGet server details
    + Data and Script locations
    + Check for newer versions
    + License

- Code Signing Certificate

    A Code Signing Certificate is needed for this project's published scripts

    + Obtain certificate
        * The private key will be retained by me
    + The public key and any other relevant information will be kept in the default configuration file

- Error handling

    + Add logging
    + Add error handling
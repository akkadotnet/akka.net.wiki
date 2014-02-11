We don't yet have an official [NuGet](http://www.nuget.org/) package for Pigeon given how new the project is.

However, you can build one locally using the Rake build system included in this repository.

## Building Pigeon
Pigeon uses [Albacore (Rake)](http://albacorebuild.net/) for builds. The commands are simple, but you will need to install Ruby on your system in order to execute any Rake commands.

We recommend using the [Rails Installer for Windows](http://railsinstaller.org/).

### Running Build Tasks
To run a basic build a Pigeon, open a command prompt to the root directory of your Pigeon repository and type the following command:

````
C:\Pigeon> rake
````

This will automatically invoke a simple MSBuild of your local copy of Pigeon.

### Version Management
Pigeon's Rake file includes the ability to increment the version number for new releases.

Pigeon follows the standard .NET version number convention: `{Major Version}.{Minor Version}.{Revision}.{Build}`.

You can modify the build number using the following commands:

* `rake bump_build_number` - bumps the **build** number.
* `rake bump_revision_number` - bumps the **revision** number.
* `rake bump_minor_version_number` - bumps the **minor version** number.
* `rake bump_major_version_number` - bumps the **major version** number.

### Creating NuGet Distributions
To create a NuGet distribution, you can run the following command:

````
C:\> rake nuget
````

This will create a new instance of all Pigeon NuGet packages in the `/build/` folder, using Release configuration settings.

If you need to create a Debug configuration NuGet package, then you can use the `nuget_debug` command instead.
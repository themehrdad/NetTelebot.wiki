The following tools and components are used for development:

## For the [main project](https://github.com/themehrdad/NetTelebot):

The main project for the development of the library. In addition to the project, the library consists of an application for testing in debug mode. And the project for unit tests.

For all project target framework is .NETFramework 4

### Tools

* Microsoft Visual Studio Community 2015. Version 14.0.25425.01 Update 3. 
* Server of continuous integration [Team City](https://jetbrains.ru/products/teamcity/). Version 10.0.4 (build 42538)
* [Codacy](https://www.codacy.com/product) for code reviews.
* [NuGet Package Explorer](https://github.com/NuGetPackageExplorer/NuGetPackageExplorer) to publish the nuget package on [nuget.org](https://www.nuget.org/)

### Components

For [NetTelebot](https://github.com/themehrdad/NetTelebot/tree/master/NetTelebot) project:

* [Newtonsoft.Json](http://www.newtonsoft.com/json) v. 7.0.1 
* [RestSharp](http://restsharp.org/) v.105.1.0

For [NetTelebot.Commands](https://github.com/themehrdad/NetTelebot/tree/master/NetTelebot.Commands) project:

* [NDatabase](http://ndatabase.wixsite.com/home) v.3.8.0
* NetTelebot.dll add as references from NetTelebot/bin/Debug (or Release) folder

For [NetTelebot.Commands.TestApplication](https://github.com/themehrdad/NetTelebot/tree/master/NetTelebot.Commands.TestApplication) project:

* NetTelebot add as References from NetTelebot/bin/Debug (or Release) folder
* NetTelebot.Commands.dll add as references from NetTelebot.Commands/bin/Debug (or Release) folder
* NetTelebot.Test.dll add as references from NetTelebot.Test/bin/Debug (or Release) folder

For [NetTelebot.Tests](https://github.com/themehrdad/NetTelebot/tree/master/NetTelebot.Tests) project:

* [CredentialManagement](http://credentialmanagement.codeplex.com/)
* [NUnit](http://nunit.org/)
* NetTelebot add as References from NetTelebot/bin/Debug (or Release) folder

For a [companion project](https://github.com/vertigra/NetTelebotTestApp), the description will be later.
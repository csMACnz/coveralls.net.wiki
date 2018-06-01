
<img align="right" width="256px" height="256px" src="http://res.cloudinary.com/csmacnz/image/upload/v1419318612/coverallsNet-256_lnjetq.svg">

Coveralls uploader for .Net Code coverage of your C# source code. Should work with any code files that get reported with the supported coverage tools, but the primary focus is CSharp, and the .Net ecosystem of tooling.

The aim of this tool is to be the go-to .Net Coverage publisher to [coveralls.io](https://coveralls.io/) for all code coverage tools that work with .Net code, on windows and linux/mac (with mono and dotnet).

Samples
-------

Sample applications using Coveralls.net to publish their results can be found in the [csmacnz/Coveralls.net-Samples](https://github.com/csmacnz/Coveralls.net-Samples) Project.

Nuget
-----

The package is available on nuget, now as a dotnet tool (as of dotnet 2.1 support in version 1.0.0). This tool runs cross platform under the dotnet sdk.  There is also (as of 1.0.0) zip versions that are stand-alone apps targeting specific platforms. You can find links to these [under GitHub Releases](https://github.com/csMACnz/coveralls.net/releases).

Version 0.7.0 and 0.8.0 are available on nuget, which include the .Net executable that runs on .net on windows and mono on linux.

You can view the [nuget package page](http://nuget.org/packages/coveralls.net/) for more details.


Coverage Support
----------------

Currently, coveralls.net supports opencover, monocov and Visual Studio's vstest.console.exe/CodeCoverage.exe tools. See the full tool support list, and future support here: [Coverage-Support](https://github.com/csMACnz/coveralls.net/wiki/Coverage-Support)

Issues
------

Follow development progress, report bugs and suggest features using [github issues](https://github.com/csMACnz/coveralls.net/issues) (also available at [waffle.io](https://waffle.io/csmacnz/coveralls.net))

Follow The App
--------------

You can ask questions and get updates using the twitter account [coveralls.net (@coverallsdotnet)](https://twitter.com/coverallsdotnet).

Contributers
------------

Mark Clearwater (Primary Owner)
* [@csMACnz](https://twitter.com/csmacnz) on twitter
* [csMACnz](https://github.com/csMACnz) on github
* <csmacnz@csmac.co.nz> on email

Badges
------

For fun, here are the project's badges:

[![License](http://img.shields.io/:license-mit-blue.svg)](http://csmacnz.mit-license.org)
[![NuGet](https://img.shields.io/nuget/v/coveralls.net.svg)](https://www.nuget.org/packages/coveralls.net)
[![NuGet](https://img.shields.io/nuget/dt/coveralls.net.svg)](https://www.nuget.org/packages/coveralls.net)
[![Badges](http://img.shields.io/:badges-22/22-ff6799.svg)](https://github.com/badges/badgerbadgerbadger)

[![Coverity Scan Build Status](https://scan.coverity.com/projects/3696/badge.svg)](https://scan.coverity.com/projects/3696)

[![Stories in Backlog](https://badge.waffle.io/csmacnz/coveralls.net.png?label=backlog&title=Backlog)](https://waffle.io/csmacnz/coveralls.net)
[![Stories in Ready](https://badge.waffle.io/csmacnz/coveralls.net.png?label=ready&title=Ready)](https://waffle.io/csmacnz/coveralls.net)
[![Stories in progress](https://badge.waffle.io/csmacnz/coveralls.net.png?label=in%20progress&title=In%20Progress)](https://waffle.io/csmacnz/coveralls.net)
[![Stories in next release](https://badge.waffle.io/csmacnz/coveralls.net.png?label=in%20next%20release&title=In%20Next%20Release)](https://waffle.io/csmacnz/coveralls.net)
[![Issue Stats](http://www.issuestats.com/github/csMACnz/coveralls.net/badge/pr)](http://www.issuestats.com/github/csMACnz/coveralls.net)
[![Issue Stats](http://www.issuestats.com/github/csMACnz/coveralls.net/badge/issue)](http://www.issuestats.com/github/csMACnz/coveralls.net)

[![Source Browser](https://img.shields.io/badge/Browse-Source-green.svg)](http://sourcebrowser.io/Browse/csMACnz/coveralls.net)
[![Open Hub](https://img.shields.io/badge/Open-Hub-0185CA.svg)](https://www.openhub.net/p/coverallsdotnet)
[![Documentation Status](https://readthedocs.org/projects/coverallsnet/badge/?version=latest)](https://readthedocs.org/projects/coverallsnet/?badge=latest)

| Branch  | Appveyor | Travis | TeamCity | AppVeyor Coverage | TeamCity Coverage |
|:-------:|:--------:|:------:|:--------:|:-----------------:|:-----------------:|
| master  |[![AppVeyor Build status](https://ci.appveyor.com/api/projects/status/m9hqgm8a38s4vke1/branch/master?svg=true)](https://ci.appveyor.com/project/MarkClearwater/coveralls-net/branch/master)|[![Travis Build Status](https://img.shields.io/travis/csMACnz/coveralls.net/master.svg)](https://travis-ci.org/csMACnz/coveralls.net/branches)|[![TeamCity Build Status](https://teamcity.jetbrains.com/app/rest/builds/buildType:OpenSourceProjects_CoverallsNet_Build,branch:master/statusIcon.svg)](https://teamcity.jetbrains.com/viewType.html?buildTypeId=OpenSourceProjects_CoverallsNet_Build&branch_OpenSourceProjects_CoverallsNet=master)|[![Coverage Status](https://img.shields.io/coveralls/csMACnz/coveralls.net/master.svg)](https://coveralls.io/r/csMACnz/coveralls.net?branch=master)|[![Coverage on TeamCity](https://img.shields.io/coveralls/csMACnz/coveralls.net/TC_master.svg)](https://coveralls.io/r/csMACnz/coveralls.net?branch=TC_master)|
| develop |[![AppVeyor Build status](https://ci.appveyor.com/api/projects/status/m9hqgm8a38s4vke1/branch/develop?svg=true)](https://ci.appveyor.com/project/MarkClearwater/coveralls-net/branch/develop)|[![Travis Build Status](https://img.shields.io/travis/csMACnz/coveralls.net/develop.svg)](https://travis-ci.org/csMACnz/coveralls.net/branches)|[![TeamCity Build Status](https://teamcity.jetbrains.com/app/rest/builds/buildType:OpenSourceProjects_CoverallsNet_Build,branch:develop/statusIcon.svg)](https://teamcity.jetbrains.com/viewType.html?buildTypeId=OpenSourceProjects_CoverallsNet_Build&branch_OpenSourceProjects_CoverallsNet=develop)|[![Coverage Status](https://img.shields.io/coveralls/csMACnz/coveralls.net/develop.svg)](https://coveralls.io/r/csMACnz/coveralls.net?branch=develop)|[![Coverage on TeamCity](https://img.shields.io/coveralls/csMACnz/coveralls.net/TC_develop.svg)](https://coveralls.io/r/csMACnz/coveralls.net?branch=TC_develop)|

Documented here is the current state of play for what coverage tools are supported, which are in progress, and a wish-list of tools to support in the future.

Supported
---------

* [OpenCover](https://github.com/sawilde/opencover)
* [Mono Code Coverage (monocov)](http://www.mono-project.com/docs/debug+profile/profile/code-coverage/)
* [Visual Studio's Dynamic Coverage](http://msdn.microsoft.com/en-us/library/dd299398%28v=vs.90%29.aspx) (based on [ReportGenerator's support](https://reportgenerator.codeplex.com/wikipage?title=Visual%20Studio%20Coverage%20Tools),  using vstest.console.exe and CodeCoverage.exe)
* [Visual Studio Coverage Export](http://msdn.microsoft.com/en-us/library/dd299398%28v=vs.90%29.aspx) (also covered by [ReportGenerator's support](https://reportgenerator.codeplex.com/wikipage?title=Visual%20Studio%20Coverage%20Tools), not sure if it can be command-line driven)
* [chutzpah](https://github.com/mmanela/chutzpah) (A JavaScript Test Runner coverage results)
* LCOV format 
* NCover (classic 1.5.x format, at least)
* [ReportGenerator](https://github.com/danielpalme/ReportGenerator) Xml format output files (to allow using RG as an intermediary for unsupported types)
* [Coverlet](https://github.com/tonerdo/coverlet) (via its opencover output format `/p:CoverletOutputFormat=opencover`)

InProgress Support
------------------

* [SharpCover](https://github.com/gaillard/SharpCover) (used by the Xamarin Community)
* [dotCover](https://www.jetbrains.com/dotcover)

Future Support
--------------

* [XR-Baboon](https://github.com/inorton/XR.Baboon) (When i can get it to export to xml)

Open an issue if your favorite coverage tool is not on this list yet.

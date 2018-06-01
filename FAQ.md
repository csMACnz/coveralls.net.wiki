**The version keeps changing when I update through nuget, how do I make my path to the csmacnz.coveralls.exe file in the packages folder dynamic in PowerShell?**

(Note that this is for version 0.8.0 or older)
you can use `$coveralls = (Resolve-Path "src/packages/coveralls.net.*/csmacnz.coveralls.exe").ToString()` to resolve and store the path, then you can call it using `.$coveralls --monocov ...`.  Just make sure you only reference one version of the nuget package, or else this will not work.

**Does this work on linux/mac?**

Yes, you can either use version 0.7.0 on linux with mono, as this is a full framework exe version, or from version 1.0.0 you can use the dotnet sdk 2.1 or above to install as a dotnet tool, and it run with dotnet on your windows, linux or mac OS.

If you want to test coverage on mac or linux, there is a coverage tool [coverlet](https://github.com/tonerdo/coverlet) which works cross-platform on dotnet, and `csmacnz.Coveralls` works well with its OpenCover output format option.  For legacy mono application support on linux you can run OpenCover under mono if you get the parameters right.
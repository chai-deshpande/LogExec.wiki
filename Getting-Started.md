# Getting Started
To start using LogExec, please add a reference to LogExec using it's nuget package.

To install LogExec, run the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console)

```
PM> Install-Package LogExec
```

If you are already using a logging provider with the Common.Logging abstraction library, then the log messages will automatically get added to your existing log files with a INFO level.
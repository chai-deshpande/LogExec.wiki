To start using LogExec, please add a reference to LogExec using it's nuget package.

To install LogExec, run the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console)

```
PM> Install-Package LogExec
```

If you are already using a logging provider with the Common.Logging abstraction library, then the log messages will automatically get added to your existing log files with a INFO level.

### Adding a logging provider
If you do not have logging configured in your application, you can do that using the following steps.

1. Add a reference to Common.Logging abstraction of the logging framework of your choice using the Package Manager Console or the Nuget Package Manager UI. All popular logging providers are available. E.g. Log4net, NLog, ELMAH, Enterprise Library, etc. The documentation for Common.Logging is available [here](http://netcommon.sourceforge.net/docs/2.1.0/reference/html/ch01.html#logging-abstract)
2. Assuming you want to use log4net provider, add a reference from nuget using the following command in the Package Manager Console
```
PM> Install-Package Common.Logging.Log4Net
```
3. Add the necessary configuration. A sample configuration for log4net is given below:
```
  <configSections>
    <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler, log4net" />
    <sectionGroup name="common">
      <section name="logging" type="Common.Logging.ConfigurationSectionHandler, Common.Logging" />
    </sectionGroup>
  </configSections>

  <common>
    <logging>
      <factoryAdapter type="Common.Logging.Log4Net.Log4NetLoggerFactoryAdapter, Common.Logging.Log4net1211">
        <arg key="configType" value="INLINE" />
      </factoryAdapter>
    </logging>
  </common>

  <log4net>
    <appender name="RollingLogFileAppender" type="log4net.Appender.RollingFileAppender">
      <file value="Logs/Console.log"/>
      <appendToFile value="true"/>
      <datePattern value="yyyyMMdd'.log'"/>
      <rollingStyle value="Date"/>
      <MaxSizeRollBackups value="30" />
      <lockingModel type="log4net.Appender.FileAppender+MinimalLock" />

      <filter type="log4net.Filter.LevelRangeFilter">
        <acceptOnMatch value="true"/>
        <levelMin value="DEBUG"/>
        <levelMax value="FATAL"/>
      </filter>

      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%property{log4net:HostName} %-5level %-25utcdate thread:%-5thread %9timestampms %logger => %message%newline"/>
      </layout>
    </appender>

    <root>
      <appender-ref ref="RollingLogFileAppender" />
    </root>
  </log4net>
```

### LogExec Usage
```
      // Enclose the code you are interested in a using block.
      using (new ExecutionTimeLogger("Useful Work"))
      {
        // Do some useful work.

        // Pretending to do useful work.
        Thread.Sleep(1500);

        // Useful work done.
      }
```

[Back to Home page](./Home)
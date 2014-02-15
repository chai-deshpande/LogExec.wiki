The log messages that are written to the log files can be overridden by adding the following entries in the respective app.config or web.config files of your application (for the message that you intend to change). See the wiki for more details.
```
  <appSettings>
    <!-- Overridden formats for execution time log messages -->
    <add key="LogExec.Message" value="Custom message exec time for {0}: {1} ms" />
    <add key="LogExec.MilestoneMessage" value="***** MILESTONE ***** Exec time for {0} => {1}]: {2} ms" />
  </appSettings>
```

The place holders for the two messages that can be overridden are explained below:
### LogExec.Message
* First place holder is the name of the execution context
* Second place holder is the execution time

### LogExec.MilestoneMessage
* First place holder is the name of the execution context
* Second place holder is the milestone name
* Third place holder is the execution time

[Back to Home page](./Home)
Simply the ability to log execution time is not very useful unless you keep monitoring the log file. Once your code is in production, more often than not the execution time for a particular piece of code will be in the acceptable range. However, once in a while you will have a user crossing the boundaries with an exceptionally large data set or a scenario that you had not anticipated causing the execution time to go through the roof. Wouldn't it be awesome to be notified if this happens?

LogExec now provides the ability to specify thresholds for warning, error and fatal log messages - obviously making use of the underlying logging provider. With this ability you can do all sorts of useful stuff like e.g. add an event viewer entry if the execution time goes above a certain level and send emails if it is in excess of yet another level. This ability is only limited by what your logging provider allows you to do. Since, most logging providers are open source these possibilities are endless.

**This is sample usage for specifying thresholds:**
```
      // Enclose the code you are interested in a using block including custom logging types
      using (var workLogger = new ExecutionTimeLogger("Dummy Work with logging types", 
                                startImmediately: true, 
                                infoOnly: false, 
                                warnAbove: 75, 
                                errorAbove: 400, 
                                fatalAbove: 800))
      {
        // Do some useful work.

        // Pretending to do useful work.
        Thread.Sleep(50);
        workLogger.LogMilestone("DAL completed");

        // Pretending to more useful work.
        Thread.Sleep(400);
        workLogger.LogMilestone("Business logic completed");

        // Pretending to more useful work.
        Thread.Sleep(400);
        workLogger.LogMilestone("External component business logic completed");

        // Useful work done.
        Thread.Sleep(100);
      }
```
[Back to Home page](./Home)
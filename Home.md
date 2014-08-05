Welcome to the LogExec wiki!

## Introduction
LogExec is a utility for logging the execution time for units/blocks of code. Often times while optimizing code for performance we need to know what is the execution time for blocks of code. LogExec can be very easily used to print the execution time for blocks of code. It abstracts all the boilerplate code of starting and stopping timers, calculating the time and logging the same.

LogExec has been implemented using the Common.Logging abstraction library so that it is not tied to any specific logging provider.

**Following is a sample usage of LogExec:**
```
// Enclose the code you want to find the execution time for in a using block.
using (new ExecutionTimeLogger("Useful work"))
{
  // Do some useful work.

  // Pretending to do useful work.
  Thread.Sleep(1500);

  // Useful work done.
}

// As soon as the ExecutionTimeLogger instance is disposed the execution time 
// is logged (as shown below) using the logging framework that you are using in your code.
```

**Sample log file entry:**
```
INFO 2014-01-13 20:09:52,918 thread:9 1678ms LogExec.ExecutionTimeLogger => Execution time for [Console Sample]: [1500] ms
```

## Getting Started
Visit [Getting Started](./Getting-Started) on information about referencing LogExec from the [LogExec Nuget package](https://www.nuget.org/packages/LogExec/), adding a logging provider and the basic usage of LogExec.

## Reference
Read the reference of the `LogExec.ExecutionTimeLogger class` on the [Reference page](./Reference).

## Customizing Log Messages
If you want to override the messages that are written to your log files then please refer the [Customizing Log Messages](./Customizing-Log-Messages) page.

## Execution Time Thresholds
LogExec now provides the ability to do different things based on whether the execution time crosses a particular threshold. Please refer the [Thresholds for warning, error and fatal messages](./Thresholds-for-warning,-error-and-fatal-messages) page.

[Back to Home page](./Home)
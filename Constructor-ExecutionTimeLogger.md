**Parameters**

Name | Type | Description
--- | --- | ---
executionContext | String | The execution context is used to print in the log file.
startImmediately | bool | Starts the timer immediately (default). If false is passed, then you must call the Start method when you want the timer to kick into action.
infoOnly | bool | Logs messages only using the Info type (default). If false is passed, then you can specify different thresholds for logging messages as a warning, error or fatal message.
warnAbove | long | Logs messages using the Warning type if the elapsed time goes above this threshold (in milliseconds). The default value is 100 ms.
errorAbove | long | Logs messages using the Error type if the elapsed time goes above this threshold (in milliseconds). The default value is 500 ms.
fatalAbove | long | Logs messages using the Fatal type if the elapsed time goes above this threshold (in milliseconds). The default value is 1000 ms.

[Back to Reference](./Reference)
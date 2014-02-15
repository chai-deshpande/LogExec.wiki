## ExecutionTimeLogger Class
This class is used to log the execution time for the code that executes within its scope.

### Constructors
Name | Description
--- | ---
[ExecutionTimeLogger](./reference/ExecutionTimeLogger) | Initializes an instance of the ExecutionTimeLogger class

### Properties
Name | Description
--- | ---
[ExecutionTime](./ExecutionTime) | Returns the current execution time since the creation of ExecutionTimeLogger and based on whether the timer is started/stopped/paused/resumed.

### Methods
Name | Description
--- | ---
[Start](./Start) | Starts the LogExec timer if it is not already running.
[Stop](./Stop) | Stops the LogExec timer if it is running.
[Pause](.Pause) | Pauses the LogExec timer used to calculate the execution time.
[Resume](.Resume) | Resumes the paused LogExec timer.




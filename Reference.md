## ExecutionTimeLogger Class
This class is used to log the execution time for the code that executes within its scope.

### Constructors
Name | Description
--- | ---
[ExecutionTimeLogger](./Constructor-ExecutionTimeLogger) | Initializes an instance of the ExecutionTimeLogger class

### Properties
Name | Description
--- | ---
[ExecutionTime](./Properties-ExecutionTimeLogger) | Returns the current execution time since the creation of ExecutionTimeLogger and based on whether the timer is started/stopped/paused/resumed.

### Methods
Name | Description
--- | ---
[LogMilestone](./Methods-ExecutionTimeLogger) | Logs the effort in milliseconds since the beginning of the execution timer. Includes execution time for all previous milestones (if any).
[Log](./Methods-ExecutionTimeLogger) | Logs the effort in milliseconds since the beginning of the execution timer.
[Start](./Methods-ExecutionTimeLogger) | Starts the LogExec timer if it is not already running.
[Stop](./Methods-ExecutionTimeLogger) | Stops the LogExec timer if it is running.
[Pause](./Methods-ExecutionTimeLogger) | Pauses the LogExec timer used to calculate the execution time.
[Resume](./Methods-ExecutionTimeLogger) | Resumes the paused LogExec timer.


[Back to Home page](./Home)

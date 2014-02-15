### LogMilestone
Logs the effort in milliseconds since the beginning of the execution timer. Includes execution time for all previous milestones (if any).

**Parameters**

Name | Type | Description
--- | --- | ---
mileStoneName | String | The display name of the milestone.

### Log
Logs the effort in milliseconds since the beginning of the execution timer. Includes execution time for all previous milestones (if any).
If you are using the `ExecutionTimeLogger class` in a using block, then the `Dispose` method automatically calls this method. This method will need be called explicitly only if you are not using a `using block`.

**Parameters** _(None)_

### Start
Starts the LogExec timer if it is not already running.

**Parameters** _(None)_

### Stop
Stops the LogExec timer if it is running.

**Parameters** _(None)_

### Pause
Pauses the LogExec timer used to calculate the execution time.

**Parameters** _(None)_

### Resume
Resumes the paused LogExec timer if it is already paused.

**Parameters** _(None)_


[Back to Reference page](./Reference)
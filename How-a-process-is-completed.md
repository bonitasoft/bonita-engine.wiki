# Process completion procedure

## What starts the procedure

Process completion can be started by:
* the last flownode of the process terminates (either normally or if a flownode is aborted/cancelled).
* the process is aborted/cancelled

## The procedure
There are three steps to the standard completion procedure:
* If the process has been aborted (an error occurred for example...), the trigger error events of the process are executed, if there are any.
* unregisterEventSubProcess
* handleProcessCompletion
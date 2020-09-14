# Process completion procedure

## What starts the procedure

Process completion can be started by:
* the last flownode of the process terminates (either normally or if a flownode is aborted/cancelled).
* the process is aborted/cancelled

## The procedure
There are three steps to the standard completion procedure:
* unregisterEventSubProcess: we remove the waiting events associated with the subprocesses of the current process
* handleProcessCompletion: we set the state of the process to what it needs to be (standard flow is to set is to **Completed**) and execute **ON_FINISH** process connectors.
* We call notifyChildFinished() to notify a potential callActivity that the process finished.

## Aborting/Cancelling the process

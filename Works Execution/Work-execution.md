_draft_


# Locking

Each work needs to lock resources to be executed.
It is unable to lock the given resource, it's execution is rejected and the work is put at the end of the queue

# Retry mechanism

When a work fails but we identify that the issue that caused the work to fail is a temporary issue, we:
* put it at the end of the queue
* set a date before which the work should not be retried
* increment the `retryCount` of the `WorkDescriptor`

# Audit


A special logger can help identify potential issue of work execution:

```
29-Jul-2020 17:24:04.674 AVERTISSEMENT [Bonita-Worker-1-09] org.bonitasoft.engine.work.audit.AuditListener.abnormalExecutionStatusDetected Potential abnormal execution detected - cause TOO_MANY_EXECUTIONS. org.bonitasoft.engine.work.WorkDescriptor@323b63d6[uuid=55a92f06-7061-43e9-8523-1c6955a26fc2,type=EXECUTE_FLOWNODE,tenantId=1,parameters={processDefinitionId=XXXX, processInstanceId=XXXX, stateCanceling=false, stateExecuting=false, stateId=37, stateAborting=false, flowNodeInstanceId=CCC},retryCount=Y,executionThreshold=2020-07-29T06:24:04.674Z,executionCount=10,registrationDate=2020-07-29T06:11:44.943Z,abnormalExecutionDetected=true]
```

In that case the warning tells us the work was taken for execution but not completed 10 times.

We can see here:
* `executionCount` is the counter of every time was taken for execution.
* `retryCount` is the counter of each time the work failed because of a retryable exception.





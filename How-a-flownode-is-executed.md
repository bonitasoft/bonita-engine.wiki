# How a flownode is executed

A flownode execution can come:
* from an API call
* from a specific work triggered by the Engine internally)

When the call comes from the API (generally a human task executed from the Bonita Portal), some verificaitons are done, contract data are checked and stored in database, then a work is triggered to execute the flownode. Then the rest is similar to the work execution below.  

## Work-specific logic when executing a flownode

When a flownode needs to be executed by the Bonita Engine, a Work (execution unit) is generated and executed in background.
Works are wrapped into other works and add specific bahaviours.

An **ExecuteFlowNodeWork** is wrapped in a **TxBonitaWork**, to ensure everything is executing inside a transaction,  
which is itself wrapped into a **LockProcessInstanceWork**, to allow to lock any concurrent access to the same process instance,  
which is itself wrapped into a withContext" work, to give context on process definition, etc...  
which is itself wrapped into a **InSessionBonitaWork**, to set the tenant context (tenantId).

BonitaThreadPoolExecutor is responsible for executing the work.

* So the top-level work (of type **InSessionBonitaWork**) sets the tenantId and then calls work() on its wrapped lower-level work, which is of type **ProcessInstanceContextWork**.
* **ProcessInstanceContextWork** fills in some context information and then calls work() on its wrapped lower-level work, which is of type **LockProcessInstanceWork**.
* **LockProcessInstanceWork** [[tries to obtain an exclusive lock|Work-locking]] on the containing process instance corresponding to the flownode to execute:
  * If it cannot get the lock within 20ms (by default), a LockTimeoutException is thrown so that the work is placed at the end of the work queue, for later execution
  * In any case, if the lock has been obtained, it is released after the execution (in a `finally` block)
* Then the wrapped **TxBonitaWork** is executed, which wraps the wrapped work into a JTA transaction
* Then the ExecuteFlowNodeWork is executed

ExecuteFlowNodeWork verifies the flownode is in the required state and has not changed in the meantime.  
If the state of the flownode has changed, a SWorkPreconditionException is thrown.  
Otherwise, FlowNodeExecutorImpl calls execute() which calls stepForward() (as if the flownode is executed though the API), as described below.

## FlowNode execution

* We position the thread classloader in the process classloader.
* We execute the current state, and return the next state
* If the execution of the state is finished (unlike when executing connectors, where the state remains the same), we update the state of the flownode with the next state that should be executed (some states should not be executed. ❓  Why?). (*)
* Then, if the next state requires to be executed as well, we register a work to go on (execute next flownode state if state is not stable, or notify child finished if state is terminal).

(*) to determine the next state, we execute the `shouldBeExecuted()` code of each state (defined by the state transitions) until one returns true. This code may executed things, not only return a boolean. If it returns true, we stop and update the state of the flownode with that one.



⚠️ InterruptedFlowNodeState could be removed, as it seems not used



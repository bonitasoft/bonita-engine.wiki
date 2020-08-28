# How a flownode is executed

A flownode execution can come:
* from an API call
* from a specific Work

When flownode execution come from a work, the specific part is described just below.  
Then the logic of the [execution itself](#flownode-execution) is the same as for the API call.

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
* **LockProcessInstanceWork** tries to obtain an exclusive lock on the containing process instance corresponding to the flownode to execute:
  * If it cannot get the lock within 20ms (by default), a LockTimeoutException is thrown so that the work is placed at the end of the work queue, for later execution
  * In any case, if the lock has been obtained, it is released after the execution (in a `finally` block)
* Then the wrapped **TxBonitaWork** is executed, which wraps the wrapped work into a JTA transaction
* Then the ExecuteFlowNodeWork is executed

ExecuteFlowNodeWork verifies the flownode is in the required state and has not changed in the meantime.  
If the state of the flownode has changed, a SWorkPreconditionException is thrown.  
Otherwise, FlowNodeExecutorImpl calls execute() which calls stepForward() (as if the flownode is executed though the API), as described below.

## FlowNode execution
This flow is common for a work executing the flownode, or for an API call.

We position in the process classloader.
Executes the current state, and returns the next state, if the execution of the state is finished (otherwise, like when executing connectors, the state remains the same).
We update the state of the flownode with the next state (if applicable) that should be executed (some states should not be executed. ❓  Why?).





⚠️ InterruptedFlowNodeState could be removed, as it seems not used



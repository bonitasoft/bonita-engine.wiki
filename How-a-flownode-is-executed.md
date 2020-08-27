# How a flownode is executed

## ExecuteFlowNodeWork

When a flownode needs to be executed by the Bonita Engine, a Work (execution unit) is generated and executed in background.
Works are wrapped into other works and add specific bahaviours.

**ExecuteFlowNodeWork**'s are wrapped in a **TxBonitaWork**, to ensure everything is executing inside a transaction,  
which is itself wrapped into a **LockProcessInstanceWork**, to allow to lock any concurrent access to the same process instance,  
which is itself wrapped into a withContext" work, to give context on process definition, etc...  
which is itself wrapped into a **InSessionBonitaWork**, to set the tenant context (tenantId).
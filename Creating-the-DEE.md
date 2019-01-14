Once you have created and configured a bounded context model and event store the DEE is created by passing to a factory method, no further configuration is required.

```
var accountsModel = new BoundedContextModel()
  .WithAccountsContext();

var eventStore = new SqlEventStore()
  .WithConnectionString("ACME.ERP")
  .WithSchema("accounts")
  .WithEventTable("Events")
  .WithCreateDatabase();

var domainEngine = DomainFactory.CreateDomainExecutionEngine(accountsModel, eventStore);
```

Next [[Exception Handling]]

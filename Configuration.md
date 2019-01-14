Where the domain implementation follows the default conventions there is minimal configuration required, however there are some aspects that cannot be inferred from the domain classes and must be provided to the DEE through configuring its understanding of the model.  The DEE also requires instruction on how and where to persist the events that represent the state of the model.

# Domain Model

The DEE’s understating of the domain model is represented by the BoundedContextModel class, this provides at run-time the knowledge of the type structure and interaction of the aggregates, event handlers, command and events the make up the domain its responsible for running.

The simplest way to configure the bounded context model is to use an extension method that scans one or more assemblies for types with signatures matching the default conventions, e.g.

```
var accounting = new BoundedContextModel().WithAssemblyContaining<GeneralLedger>();
```

This will discover all the domain objects in your model, however there is a little configuration required for some event handlers.

For event handlers that require state, i.e. their behavior is dependent not only on the current event but previous events they have processed, it is required to provide how the event handlers identifier will be inferred from the events e.g.

```
var accounting = new BoundedContextModel()
    .WithAssemblyContaining<GeneralLedger>()
    .WithEventHandler<AccountCredited, AccountAudit>(e => e.EventBody.AccountNumber );
```

NB by default event handlers are assigned an identifier derived from their type and the identifier o the current event; the result being unique enough for idem-potency within the same domain but does not allow any state to be derived from previous events the handler has processed as the identifier is different each time it’s called.

Process managers require another additional piece of configuration to tell the DEE where to route the commands that they create by pointing the DEE to the property on the command that is the aggregates identifier, e.g.

```
.WithEventHandler<AccountCredited, AccountLedger, RecordCreditTransaction>(e => e.EventBody.AccountNumber, c.AccountNumber );
```

For process managers that don’t have state the aggregate identifier for the commands they generate is assumed to be the first property declared on the command type; to change this use the same method as in the above example.

Note that the event identifiers returned by these configurations are also internally prefixed with the event handler type name, this avoids having different types of event handler processing the same events deriving the same identifier. 

# Event Store

The second piece of configuration the DEE requires is an IEventStore implementation.  Two are provided by optional DEE packages, an in-memory event store and a SQL Server event store.

## In Memory Event Store

The in memory event store keeps the run-time model in memory between calls to the DEE but offers no persistence to disk and requires no further configuration.  Intended mainly as a simpler alternative to setting up stubs when writing domain unit tests that include the DEE.  To use the in memory event store, add the Domain.Engine.InMemory package and create an instance of the InMemroyEventStore class to pass to the DEE.

## SQL Event Store

This event store implantation persists the domain events to a SQL Server database table.   By default, the event store uses a table name Events in the dbo schema, to customize these use the fluid configuration methods, e.g.

```
var eventStore = new SqlEventStore()
    .WithConnectionString("ACME.ERP")
    .WithSchema("accounts")
    .WithEventTable("Events")
    .WithCreateDatabase();
```

NB to apply a custom schema or table name the connection string must also be configured.

To allow multiple different event tables in the same database they must all be in different schema and to support this approach a separate migration table from the default used by Entity Framework, named __EventStoreMigrationHistory, is created in each schema.

The SQL Event Store requires the same bounded context model as the DEE as it requires knowledge of the domain classes to deserialize stored events.

## Snapshots

Snapshots can be useful when a domain contains aggregates that process many events over their lifetime, by creating snapshots at certain points the engine can re-hydrate the aggregate from the latest snapshot and any events that have occurred since the snapshot was taken.

Support for snapshots needs to be provided by the event store through implementation of an additional interface, ISnapshotRepository.  If the event store passed to the DEE supports this interface, then snapshots will be taken for aggregates that have had a snapshot frequency specified in the bounded context model, for example:

```
var accounting = new BoundedContextModel()
    .WithAssemblyContaining<GeneralLedger>()
    .WithSnapshot<GeneralLedger>(frequency: 50);
```

The DEE will use this model configuration to attempt to snapshot the General Ledger aggregate every 50 events.

The default serialization behavior for snapshots is to create a JSON representation of the target aggregates private fields, to ensure your aggregate re-hydrates correctly then all required state must be represented by serializable fields.

Next [[Creating the DEE]]

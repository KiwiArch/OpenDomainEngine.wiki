Ode relies on the domain model being implanted following certain conventions, these are configurable but the default convention follows typical C# approaches used by solutions following DDD and using CQRS type architectural approaches. 

The conventions take the form of design approaches and naming standards that the domain implementation must follow.

# Aggregate Roots

The general convention for aggregate roots is that they will accept business actions in the form of commands, process related business logic and then return a response the encapsulates the outcome of the request and the change of state made to the domain aggregate.  These requests and responses become the domain commands and events.

Note that there is an assumption that aggregate commands will always succeed, with any differences of outcome based on internal state will be reflected in the response returned.  If the command fails any guards in the business logic and cannot be processed at all then an exception must be thrown. 

It is not best practice to have an aggregate internally depend on an external web service or other infrastructure that may not be available, these interactions should be taken care of in service layers or event handlers. 

The explicit convention that the DEE expects is that the Aggregate Root will expose methods named When that take a single parameter with the type of the command that they process and return a type that encompasses the outcome and any changes of aggregate state, e.g.

```
public AccountCredited(CreditAccount command) { … }
```

Additionally, it is expected that aggregates will segregate their business rules from their state updates and use the same object they return from the command to achieve this, using an internal method named Then; this approach gives both good separation of concerns and enable the DEE to use event sourcing to re-hydrate aggregates.  The Then method corresponding the When method above would be:

```
private void Then(AccountCredited stateChange) { … }
```

Note that whilst the When method should be public the Then method may be private, also that while void is used in the example the Then method may have a return type if the aggregate wishes to use one itself, common pattern being to return the state change object to allow for calling the Then method inline in simple command method implementations, e.g.:

```
public AccountCredited(CreditAccount command) 
{
    return this.Then(new AccountCredited( … )); 
}

private AccountCredited Then(AccountCredited stateChange) { … }
```

## Returning Multiple Events

Whilst it’s not recommended to do commonly, aggregates can return multiple events from a single command.  The DEE examines the object returned from a command method and extracts any members that match event types and publishes these as separate events.

In the following example two events are returned from a command method by containing them in a generic Tuple class, the matching Then methods are enough for DEE will identify these as events types and publish them separately.  The container Tuple itself has no Then method or other event handlers and therefore isn’t published.

```
public Tuple<AccountCredited, BalanceChanged>(CreditAccount command) { … }

private void Then(AccountCredited stateChange) { … }

private void Then(BalanceChanged stateChange) { … }
```

It is also supported that one or more of the members can be null which allows for optional events to be returned, e.g.

```
public Tuple<AccountDebited, AccountOverdrawn>(CreditAccount command) 
{ … }
```

This demonstrates a case where one event, account overdrawn, is in most cases not required and can be returned as null.

Before using multiple return events consider carefully if your events can’t be better modeled using event inheritance.

# Event Handlers

The general convention for event handlers is that they will accept the events produced by aggregates in response to their commands and either perform actions that have no further direct response on the domain, i.e. they are read store builders or they call external services, or are process managers that issue command commands to domain objects to provide a process flow between aggregates.

The explicit convention is that, like aggregates, they will implement a When method, but unlike an aggregate these take an event type and either return void or in the case of a process return a new command, e.g.

```
public void When(AccountCredited @event) { … }

public RecordCreditTransaction When(AccountCredited @event) { … }
```

Note that unlike aggregates, event handlers do not implement a Then method; this is because event handlers do not declare their own state, rather any state they need to manage their behavior comes from the aggregate events they have processed.

# Event Inheritance
The DEE supports event inheritance that allows event handlers to subscribe to more generalized events, considering these events:

```
public class AccountBalanceChanged { … }

public class AccountCredited : AccountBalanceChanged { … }

public class AccountDebited: AccountBalanceChanged { … }
```

Event handlers that subscribe to AccountBalanceChanged will receive these notifications when any of the three event types are emitted by an aggregate.

Next [[Configuration]]

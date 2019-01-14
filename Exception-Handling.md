By default, the DEE allows all exceptions back up the stack for the host application to handle. 
 
The default behavior can work well with in memory instances as all transactional updates performed by the DEE are aborted effectively resetting the DEE to the its state from before the command that triggered the exception occurred. 
 
NB after handling an exception the in memory cache of the DEE is invalided causing all aggregates and event handlers to re-hydrate from the backing store next time they are activated.

If the default behavior doesn’t suite them the DEE has two approaches for customizing exception handling:

# Exception Events

The DEE can be configured to wrap exceptions in a custom event to be published like any other domain event.  This feature is intended for scenarios where the aggregate roots raise exceptions as part of the domain logic to keep the domain implementation simple whilst also having expressive events representing the outcome of the command.   

Exception events become part of the aggregate history, increment the aggregate version and contribute to its state.

Exception events are configured as part of the bounded context model, e.g.

```
new BoundedContextModel()
    .WithAssembly<MyDomain>()
    .WithExceptionEvent<MyExceptionEvent>((e) => new MyExceptionEvent(e));
```

This will cause any exception caught by the DEE to be passed to a delegate that returns an instance of MyExceptionEvent. 

More control is possible by defining an exception type, e.g.

```
.WithExceptionEvent<ArgumentException, MyDomainExceptionEvent>((e) => new MyDomainExceptionEvent(e))
```

This will return an object to be treated an event for any exception either of or descending from the exception type ArgumentException.

NB the DEE will only generate one event per exception which will be the closest type match.

## Exception Handler Delegates
Coming soon, maybe.

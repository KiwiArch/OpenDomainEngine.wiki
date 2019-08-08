The Domain Execution Engine, henceforth referred to as DEE, is a simple* encapsulated infrastructure implementation to support applications developed following Domain Drive Design principals.  Its intention is to provide the infrastructure necessary to run a typical best practice DDD implementation in a simple manner that does not bleed in to implementation of the domain objects themselves.  

The DEE has two principal design goals:
1. To allow compilation and unit testing of the domain layer objects without having any need to reference or stub any infrastructure. 
2. To prove a synchronous easily consumable execution environment for domains with the absolute minimum of external dependencies and setup needed to run.

To achieve the first goal, the DEE relies on convention and hexagonal architecture approaches to interact with the domain layer; without the domain layer having to implement any base classes or interfaces that can lead to the grey area where the implementation of business and infrastructure requirements are mixed together.

To achieve the second goal, the DEE can be configured to complete the processing of a command, its event and any follow on commands and events within the same bounded context all within a single synchronous method call that returns the aggregated list of domain events produced in response to the originating command.  It also takes responsibility of ensuring the state of the aggregates and event handlers are persisted, provides idem-potency and correlates all messages in a command chain.

The DEE can also be configured to run in a distributed and asynchronous manner and has supporting packages for Microsoft Service Fabric, Event Bus and GYES.  

Next [[Conventions]]

*honestly, it's simple once you learn to ignore all the complex bits.
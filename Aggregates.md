# Aggregate Roots

[Example Aggregate Root](https://github.com/volak/DDD.Enterprise.Example/blob/master/Domain/Domain.Accounting.Aggregates/Account/Account.cs)

Roots in Aggregates.NET are defined as the root Entity in a tree of potential children.  Functionally they are identical to Entities, except that aggregate roots are able to be retrieved from the UnitOfWork instance itself whereas entities need to be retrieved from a parent aggregate or entity.

They are loaded by accessing the root repository from the unit of work instance.  All changes while handling a message from NServiceBus are not committed until the unit of work is terminated via NServiceBus.  

`_uow.Repository<[Root]>().Get([Id]);`

Roots defined in Aggregates.NET need a private parameterless constructor.  This is to prevent someone from accidentally new`ing a root.  Roots must be created via the repository because the repository actually injects service instances into it that it needs to function.

Roots also need to define a set of Handle methods which correspond to events it wants to perform actions on, as well as methods for your business logic.

## Entities vs Roots

Debated all over DDD message boards.  In Aggregates.NET everything starts with the root entity.  From there you can have infinite parenthood of child entities.  An example would be an aggregate root `Account` which would have a child entity `Entry` perhaps.  And you can even add a child entity to `Entry` if you like - though obviously your business language would determine what objects exist and their relations.


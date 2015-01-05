# Aggregate Roots

[Example Aggregate Root](https://github.com/volak/DDD.Enterprise.Example/blob/master/Domain/Domain.Inventory/Items/Item.cs)

Roots in Aggregates.NET are defined as Entities who can hold other Entities.  Functionally they are identical to Entities, except they have added methods to retrieve Entities.

They are loaded by accessing the root repository from the unit of work instance.  All changes while handling a message from NServicebus are not committed until the unit of work is terminated via NServicebus.  

`_uow.Repository<[Root]>().Get([Id]);`

Roots defined in Aggregates.NET need a private parameterless constructor.  This is to prevent someone from accidentally new`ing a root.  Roots must be created via the repository because the repository actually injects service instances into it that it needs to function.

Roots also need to define a set of Handle methods which correspond to events it wants to perform actions on, as well as methods for your business logic.

## Entities vs Roots

Debated all over DDD message boards.  In Aggregates.NET roots ARE entities but only roots can contain entities.  Entities are also not stored as independent streams.  They are stored inside the aggregate's event stream - so in essence entities cannot exist without an aggregate root.


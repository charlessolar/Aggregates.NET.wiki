# Entities

[Example Entity](https://github.com/volak/DDD.Enterprise.Example/blob/master/Domain/Domain.Inventory/Items/SerialNumbers/SerialNumber.cs)

Entities in Aggregates.NET represent a collection of value objects who need independent state but can't exist without an aggregate root.  Entities can contain business logic and handle events related to itself, but all events raised by the entity are stored in the aggregate root's event stream.  

To load an entity, you must first retrieve the aggregate root which will then have methods to get or create an entity. 

```C#
var item = _uow.Repository<Item>().Get(command.ItemId);
var serial = item.Entity<SerialNumber>().New(command.SerialNumberId);
```

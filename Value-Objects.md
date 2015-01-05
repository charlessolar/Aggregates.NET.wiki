# Value Objects

[Example Value Object](https://github.com/volak/DDD.Enterprise.Example/blob/master/Domain/Domain.Inventory/Items/ValueObjects/Price.cs)

Value objects are immutable types which contain usually a set of properties which represent a type.  A classic example is an address.

Value objects in Aggregates.NET implement IEquatable and should be considered a super set of the system's basic types.  All properties on a value object should be private set because you can only update a value object by creating a new one.

Here is an example of interacting with a value object in an entity's method from [the example](https://github.com/volak/DDD.Enterprise.Example/blob/master/Domain/Domain.Inventory/Items/SerialNumbers/SerialNumber.cs)

```C#
public void TakeQuantity(Decimal Quantity)
{
    var newQuantity = new ValueObjects.Quantity(this.Quantity.Total - Quantity);

    var spec = new Specifications.Quantity { MinValue = 0 };
    if (!spec.IsSatisfiedBy(newQuantity))
        throw new BusinessLogicException("Can't take more quantity than is on hand");

    Apply<QuantityTaken>(e =>
    {
        e.SerialNumberId = this.Id;
        e.Quantity = Quantity;
     });
}
```

The new value object is created by taking the existing value object into account.  Then a specification is created to validate the state of the value object.  Finally if the VO passes the test an event is raised to reflect the new status of the entity.
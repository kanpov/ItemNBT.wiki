# Search Operations

Search operations are essential to managing your `ItemData` instances.\
When you create an `ItemData`, you want to actually use that instance to do something with it.

This kind of functionality is provided by the search methods in `ItemDataManager`.\
Let's go through each type!

## GetAll - full search

`getAll` is the first type of search to operate on _multiple instances_.

It only requires an `ItemStack` to scan, and returns an `ImmutableList` of all `ItemData` instances attached to that `ItemStack`.\
You can process that `ImmutableList` and do whatever you need with each instances.

Here's an example:

```java
// Call the getAll search
final ImmutableList<ItemData> results = ItemDataManager.getAll(stack);
// Operate on these instances
results.forEach((result) -> {
    // Do whatever you want with each instance
});
```
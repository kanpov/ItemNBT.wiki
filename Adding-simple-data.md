# Simple example

Let's start from the basics and make an item with a serialized property - `counter` of type `int`, that we'll\
increment every tick and display on the player's screen.

## How will this work?

Before we begin, let's dive a bit deeper into the inner workings of this library to understand what we're going to do.

#### ItemData

This library essentially provides you the ability to create `ItemData` classes attached to `ItemStack` containing the persistent (serialized) information.\
From there, your item will be able to access this information and, using the `readNbt` and `writeNbt` methods, this information will be\
written to disk and then read back in.

To break it down, let's imagine how it would work in this example:
- We have a `CounterItemData` class that implements the `ItemData` interface
- `CounterItemData` has a `public int counter;` which we access from the `CounterItem` class (our actual item)
- `CounterItemData` implements the `readNbt` method where `counter` is read from NBT
- `CounterItemData` implements the `writeNbt` method where `counter` is written into NBT

In order to register your `ItemData`, you need a factory `Supplier` (often, a constructor reference) and a `Classifier`.

#### Classifier

`Classifier`s are quite simple, they tell the library under which conditions a certain `ItemData` instance should be attached to an `ItemStack`.\
Here's an example of a `Classifier`: _if the item from this stack is `MyItem`, attach `MyItemData`_.

There's also an important topic of `Classifier` safety, but we won't touch it in this tutorial.

#### ItemDataManager

Now, the last thing remaining is the `ItemDataManager` class, which serves three functions:
- Registering your `ItemData` factories under `Classifier`s so the system can actually use them
- Search operations so you can access your `ItemData` instances from your items (and use & modify data inside them)
- Compute operations which are very convenient for operating on your `ItemData` instances.

Some of these are advanced, so we'll only touch registering and the simple `get` search in this tutorial.

## The Implementation

Now, let's code our concept into reality!

#### CounterItemData

```java
// This is our ItemData, instances of which will be attached to stacks with CounterItems
public class CounterItemData implements ItemData {
    private int counter; // the actual counter property that we'll serialize and use
    
    public CounterItemData() { // this constructor will be called to create an instance for each stack
        // typically, you should set your properties to their default values in this constructor
        // later, these default values will be changed to what's stored on the disk
        counter = 0; 
    }
    
    @Override
    public void readNbt(@NotNull Item item, @NotNull ItemStack stack, @NotNull NbtCompound nbt) {
        // here, we're reading the value of counter from an NBT compound, which is stored on the disk
        counter = nbt.getInt("Counter"); // give your properties unique keys, under which they'll be stored in NBT
    }

    @Override
    public void writeNbt(@NotNull Item item, @NotNull ItemStack stack, @NotNull NbtCompound nbt) {
        // this is the opposite of the readNbt method, where we're writing the value of counter to the disk
        nbt.putInt("Counter", counter);
    }

    // Getters & setters
    
    public int getCounter() {
        return counter;
    }

    public void setCounter(int counter) {
        this.counter = counter;
    }
}
```

#### CounterItem

```java
// this is our item, which will increment the counter property every tick and display it in the tooltip
public class CounterItem extends Item {
    public CounterItem(Settings settings) { // the constructor can be left as-is
        super(settings);
    }

    // in this method, we'll search for the CounterItemData instance linked to this item's stack
    private CounterItemData getData(ItemStack stack) {
        // perform a simple search using ItemDataManager.get
        ItemData unchecked = ItemDataManager.get(stack, CounterItemData.CLASSIFIER);
        // check for null (it will be null if nothing was found)
        Objects.requireNonNull(unchecked, "Search failed. The result is null");
        // now, cast the result to CounterItemData (this isn't done automatically to prevent magic unchecked casts)
        return (CounterItemData) unchecked;
    }

    // inventoryTick is called every Minecraft tick the item is stored in a player's inventory
    // here, we'll increment the value of the counter property
    @Override
    public void inventoryTick(ItemStack stack, World world, Entity entity, int slot, boolean selected) {
        super.inventoryTick(stack, world, entity, slot, selected);
        // fetch the CounterItemData instance and increment the counter property
        CounterItemData data = getData(stack); // try to minimize the amount of searches to increase performance.
        data.setCounter(data.getCounter() + 1);
    }

    // appendTooltip builds the item's tooltip
    // here, we'll add the value of the counter property to be displayed in the tooltip
    @Override
    public void appendTooltip(ItemStack stack, @Nullable World world, List<Text> tooltip, TooltipContext context) {
        super.appendTooltip(stack, world, tooltip, context);
        // add the value to the tooltip list. the instance should be fetched the same way
        tooltip.add(new LiteralText("Counter: " + getData(stack).getCounter()));
    }
}
```

#### Entrypoint

```java
public class ExampleMod implements ModInitializer {
    // ItemData should be registered at static initialization using ItemDataManager.register
    static {
        // the preferred way to create factories is via constructor references (e.g. MyClass::new)
        ItemDataManager.register(CounterItemData.CLASSIFIER, CounterItemData::new);
    }
    
    // create an instance of our item
    public static final CounterItem COUNTER_ITEM = new CounterItem(new Item.Settings().group(ItemGroup.MISC));
    
    @Override
    public void onInitialize() {
        // register the item itself using the vanilla registries
        Registry.register(Registry.ITEM, new Identifier("example_mod", "counter_item"), COUNTER_ITEM);
    }
}
```

## Final result

This is what you should see in-game now:

![Picture of the final result](https://github.com/RedGrapefruit09/ItemNBT/raw/v2.x/content/adding_simple_data.png)

The counter is incremented, displayed, and, most importantly, **serialized!**.\
Try to log out and then log back in, and you'll see that the value won't reset!
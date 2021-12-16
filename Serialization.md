## Serialization

In this article, we'll be covering how to actually serialize your data.

It's a bit complicated, since there are _three_ ways you can do that:

- Serializing with a custom data class manually
- Serializing with a specification into a `DataCompound`
- Serializing with a specification into a `DataCompound` and linking the resulting data into a class

There's no universal answer which is best, we'll cover each and you'll make your choice.\
If you're in a rush, use the last option (described at the last section).

### Manual serialization

Let's start with serializing our data manually.

For this, we'll have to make a class that implements `CustomData`:

- All your fields are made like in a regular POJO with getters & setters
- Your constructor sets your fields to their default values
- The `getNbtCategory` must return a string identifying your class's name
- In `readNbt`, you have to read in your fields from disk by decoding from a `NbtCompound`
- In `writeNbt`, you have to write your fields back to disk by encoding to a `NbtCompound`

Our example will involve a counter item serializing an integer counter field. Here's the code:

```java
public class CounterData implements CustomData {
    private int counter;

    public CounterData() {
        counter = 0;
    }

    public int getCounter() {
        return counter;
    }

    public void setCounter(int counter) {
        this.counter = counter;
    }

    @Override
    public @NotNull String getNbtCategory() {
        return "Counter";
    }

    @Override
    public void readNbt(@NotNull NbtCompound nbt) {
        counter = nbt.getInt("Counter");
    }

    @Override
    public void writeNbt(@NotNull NbtCompound nbt) {
        nbt.putInt("Counter", counter);
    }
}
```

Okay, now that the counter is stored in the player's disk, we'll actually use that in our item.\
To perform actions on our `CounterData`, we'll make a new item class and call one of the `use` methods in the `DataClient` class.

The first `use` method that we're interested in has three arguments: the constructor reference to our class, the stack and the lambda in which we can perform any sort of operation with our data.
The instance of our `CounterData` is passed inside the lambda as an argument.

Here's the code:

```java
public class CounterItem extends Item {
    public CounterItem(Settings settings) {
        super(settings);
    }

    @Override
    public void inventoryTick(ItemStack stack, World world, Entity entity, int slot, boolean selected) {
        super.inventoryTick(stack, world, entity, slot, selected);
        
        DataClient.use(CounterData::new, stack, (data) -> { // increment our counter
            data.setCounter(data.getCounter() + 1);
        });
    }

    @Override
    public void appendTooltip(ItemStack stack, @Nullable World world, List<Text> tooltip, TooltipContext context) {
        super.appendTooltip(stack, world, tooltip, context);
        
        DataClient.use(CounterData::new, stack, (data) -> { // display the value of the counter inside the tooltip
            tooltip.add(new LiteralText(String.valueOf(data.getCounter())));
        });
    }
}
```

Our last step would be to register our newly created item to the game:

```java
public class TestMod implements ModInitializer {
    @Override
    public void onInitialize() {
        Registry.register(Registry.ITEM, new Identifier("testmod", "test_item"), new CounterItem(new Item.Settings().group(ItemGroup.MISC)));
    }
}
```

### Specification-serialization

A `Specification` is simply a template that will be used for parsing the NBT data for your item. We'll have to create it first.

There are two ways of making a `Specification`: builder and reflection.

With a builder, the code looks like this:

```java
    public static final Specification COUNTER_SPECIFICATION = Specification
            .builder("Counter")
            .addInt("Counter")
            .build();
```

This can be okay for small data structures, but as your serialization logic grows the builder code gets insanely huge.\
To combat this, we're going to create a class and use the library's reflective features to generate our `Specification` from it:

```java
@Auto
public class CounterSpecification {
    public int counter;
}
```
```java
    public static final Specification COUNTER_SPECIFICATION = Specification.create(CounterSpecification.class);
```

There's a lot more possibilities with the library's reflection features, for a deep dive, look at [this article](https://github.com/RedGrapefruit09/ItemNBT/wiki/Advanced). For now, leave it as-is.

Now, we're going to use the `DataClient`'s second `use` method to use our `Specification` to operate a `DataCompound` with our data.\
It's less convenient, which we're going to solve with third method, but still works A-OK.

The code is as follows:

```java
public class CounterItem extends Item {
    public CounterItem(Settings settings) {
        super(settings);
    }

    @Override
    public void inventoryTick(ItemStack stack, World world, Entity entity, int slot, boolean selected) {
        super.inventoryTick(stack, world, entity, slot, selected);

        DataClient.use(stack, Tests.COUNTER_SPECIFICATION, (compound) -> {
            compound.put("Counter", compound.getInt("Counter") + 1);
        });
    }

    @Override
    public void appendTooltip(ItemStack stack, @Nullable World world, List<Text> tooltip, TooltipContext context) {
        super.appendTooltip(stack, world, tooltip, context);

        DataClient.use(stack, Tests.COUNTER_SPECIFICATION, (compound) -> {
            tooltip.add(new LiteralText(String.valueOf(compound.getInt("Counter"))));
        });
    }
}
```

Register your item as shown in the first section and run the game.\
You'll see the exact same thing, but now powered with another backend.

### Linked specification-serialization

This is the final and most recommended method of serialization that links your outputted `DataCompound` into a given data structure.

It's very simple to set up and very convenient (no boilerplate NBT `get` and `put` calls and no interfacing with a raw `DataCompound`), but has some performance implications.\
To analyze that, let's see how much reflection calls each method of serialization performs:

1. **Custom-serialization**. 0 reflection calls, no reflective operations are used. The fastest method, after vanilla NBT.
2. **Specification-serialization**. A single reflection call per data type if you use reflection for generating your `Specification`s. Tiny-to-none performance impact.
3. **Linked specification-serialization**. Two reflection calls at initialization for each data type to generate the linker and spec and **also** all serialized fields of your linked type are dynamically updated every `use` call. If called every tick or more often on large structures, might cause some lag.

**The lag is minimal** in 99.9% of all cases, so you really shouldn't concern yourself with that unless you actually hit the performance wall.\
At the end of the day, you can always switch to custom-serialization or vanilla-NBT if really necessary.

Now that we've discussed the potential drawbacks, let's set up all the prerequisites:

```java
    public static final Specification SPEC = Specification.create(CounterData.class);
    // NEW: a data-link is another structure generated with reflection that handles copying all of your data
    // from and to a regular DataCompound
    public static final DataLink LINK = DataLink.create(CounterData.class);
```

Our data structure is similar to the one discussed above:

```java
@Auto
public class CounterData {
    public int state;
}
```

Now we'll demonstrate the main advantage of this approach: you can directly access our data structure.\
Here's the item code:

```java
public class CounterItem extends Item {
    public CounterItem(Settings settings) {
        super(settings);
    }

    @Override
    public void inventoryTick(ItemStack stack, World world, Entity entity, int slot, boolean selected) {
        super.inventoryTick(stack, world, entity, slot, selected);

        DataClient.use(stack, Tests.SPEC, Tests.LINK, new CounterData(), (data) -> {
            data.state++; // direct access to the data structure, very simple and convenient
        });
    }

    @Override
    public void appendTooltip(ItemStack stack, @Nullable World world, List<Text> tooltip, TooltipContext context) {
        super.appendTooltip(stack, world, tooltip, context);

        DataClient.use(stack, Tests.SPEC, Tests.LINK, new CounterData(), (data) -> {
            tooltip.add(new LiteralText(String.valueOf(data.state)));
        });
    }
}
```

Register your item as usual and launch the game. You'll again see the desired result, now made very quickly and simply.

### Next

This article described the main features of the library, you can leave now, but you should probably check out this [advanced article](https://github.com/RedGrapefruit09/ItemNBT/wiki/Advanced) describing the rest of the features, not so commonly used.
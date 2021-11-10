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

A `Specification` is simply a template that will be used for parsing the NBT data for your item.


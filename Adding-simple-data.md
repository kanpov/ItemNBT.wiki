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

TBD
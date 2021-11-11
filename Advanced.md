## Advanced

This article describes the advanced features of the library you typically might not touch.

### Composition

**Composition** is a concept of how different types of data are serialized in the library.

All data types are treated as:

- **Fields**. Regular types, such as primitives, that can be handled with a built-in or user-made type serializer.
- **Composites**. Nested types that can be broken down into other fields and other composites, which can be broken down into...

#### Fields

Okay, fields are pretty simple, but what if you have some kind of collection or other type which:

1. Cannot be broken down as a composite.
2. Is not supported by the built-in type serializers. See [here](https://github.com/RedGrapefruit09/ItemNBT/blob/v3.x/src/main/java/com/redgrapefruit/itemnbt3/serializer/BuiltinTypeSerializer.java) for a full list.

In that case, you can create a **custom** type serializer, like this one over here:

```java
public class ByteArrayTypeSerializer implements TypeSerializer<byte[]> {
    public static final ByteArrayTypeSerializer INSTANCE = new ByteArrayTypeSerializer();
    
    @Override
    public byte[] readNbt(@NotNull String key, @NotNull NbtCompound nbt) {
        return nbt.getByteArray(key);
    }

    @Override
    public void writeNbt(@NotNull String key, @NotNull NbtCompound nbt, byte @NotNull [] value) {
        nbt.putByteArray(key, value);
    }
}
```

You can specify your type serializer when creating a `Specification` with a builder like so:

```java
// ...
.add("MyByteArray", ByteArrayTypeSerializer.INSTANCE)
// ...
```

**But** if you're using reflection to generate your `Specification`, you'll have to _register_ your type serializer instead:

```java
// First parameter: the reflection class for the data type that this type serializer can handle
// Second parameter: the instance of this type serializer
SerializerRegistry.register(byte[].class, ByteArrayTypeSerializer.INSTANCE);
```

And your type serializer will be picked up automatically by the library.

#### Composites

Here's an example of the usage of a composite type.\
Let's say, we have our root data structure and a nested data structure that we use within our main one:

```java
@Auto
public class Root {
    public int rootField;
    public Nested composite; // this is a composite, it will be broken down further
}
```
```java
@Auto
public class Nested {
    public int nestedField;
}
```

For a normal data structure with a single field, for example, `x` of type int, the NBT would look like this:
`{x: 0}`

Here, we use a composite type to nest one data structure within another and, in our case, the NBT would look like this:
`{rootField: 0, composite: {nestedField: 0}}`\
The difference is quite noticeable, and you should now understand the core points of it.

### Advanced reflection

Now, let's discuss all the reflection features in detail. We've briefly covered them [here](https://github.com/RedGrapefruit09/ItemNBT/wiki/Serialization), but it was definitely not enough.

#### Automatic configuration

Here's an example of a data structure that uses automatic generation by specifying the `@Auto` annotation:

```java
@Auto
public class Example {
    public int firstField;
    public float secondField;
}
```

By using the `@Auto` annotation, we tell the system that:

1. **All** `public` fields in this class will be serialized
2. As names in the `DataLink` and `Specification`, the names of the fields will be used
3. Composites are detected by checking if the data type is _not_ present in `SerializerRegistry`

70% of the time, this configuration is perfectly fine and works really well, but there might be exceptions, for which manual configuration is used.

#### Manual configuration

```java
// No @Auto annotation, we're using manual configuration now, @Auto will revert to the old behavior
public class Example {
    // Define a new field type for the variable firstField and store it in the spec/link under the name of FirstField
    @Field(name = "FirstField")
    public int firstField;
    
    // Define another field type for the variable secondField, now we're not passing in the name, so
    // the system will use the variable's actual name (secondField) for the spec/link
    @Field
    public int secondField;
    
    // Define a composite type with the auto-generated name thirdField
    @Composite
    public ExampleTwo thirdField;
    
    // Define another composite type with the manually-set name FourthField
    @Composite(name = "FourthField")
    public ExampleTwo fourthField;
}
```

There are multiple things to note here:

- `@Auto` is no longer used, since that'd revert back to the automatic configuration
- Instead of using all `public` fields, the serialized fields are defined manually with annotations
- The `@Field` annotation represents a serialized default field
- The `@Composite` annotation represents a serialized composite
- The `@Field` and `@Composite` annotations optionally take a `name` parameter, with which you can set a custom name for the field in NBT

There's a bit more boilerplate, but a ton more customizability.

One important thing to note is **both configurations are interoperable**, meaning that you can use an `@Auto` structure inside a manually-configured structure, and vice-versa.\
This is really cool, since it really depends on your use-case which method is better and mixing them provides extra flexibility.

#### Inheritance

**This functionality is still experimental**, there is some extra work that has to be done until it is polished enough.

Last thing this system _optionally_ supports is **inheritance**.\
This might be sometimes useful, but is turned off by default, so only the _declared_ fields of the class are scanned, not including the inherited ones.

To enable inheritance for your data structures, add the `@AllowInheritance` annotation to your class definition.\
Inheritance is interoperable to both auto and manual configurations.

### Events

The last extra thing that this library provides are **events**.\
These are backed by the Fabric's Event API and are quite simple.

The definitions are grouped into classes:

- `SerializationEvents` contains events called before/after data is written into NBT.
- `DeserializationEvents` contains events called before/after data is read from NBT.
- `LinkingEvents` contains events called before/after forward and backward linking. This is only related to the linked specification-serialization method.

# Kotlin support

This page describes the support for the [Kotlin language](https://kotlinlang.org) with this library.

## Built-in compatibility

This library can safely be used with Kotlin with the built-in compatibility features.

All types in the library are annotated with `@NotNull` (and, in some cases, `@Nullable`),\
so you won't need to worry about dealing with infinite `TypeSerializer?`, `Specification?` etc.

## Extensions

There are several Kotlin extensions in the [ItemNBT-Kotlin](https://github.com/RedGrapefruit09/ItemNBT-Kotlin) library.\
These have to be **separately installed** in order to work!

Put this into your `gradle.properties`:
```properties
itemnbt_kotlin_version=1.0
```

Put this into your `build.gradle`'s `dependencies` block:
```groovy
// Depend on the extensions and include them inside your mod, like the primary library
modImplementation "com.redgrapefruit.itemnbt:itemnbt-kotlin:${project.itemnbt_kotlin_version}"
include "com.redgrapefruit.itemnbt:itemnbt-kotlin:${project.itemnbt_kotlin_version}"
```

[Fabric Language Kotlin](https://github.com/FabricMC/fabric-language-kotlin) also has to be installed!
It is needed for any Kotlin project, and the extensions, too, depend on it.

### `CustomData`

There is a `KCustomData` abstract class that stores the NBT category from constructor and overrides `getNbtCategory`, returning it.

In Java, such getters might be more convenient, but this doesn't match Kotlin's conventions.

Here's an example:

```kotlin
class MyCustomData : KCustomData("MyNbtCategory" /* just pass the category in the constructor */) {
    override fun readNbt(nbt: NbtCompound) {
        // deserialize your data here
    }

    override fun writeNbt(nbt: NbtCompound) {
        // serialize your data here
    }
}
```

### `DataClient`

There are wrappers for `DataClient` calls as Kotlin top-level functions for extra convenience.

Here are the function definitions for them, they have the same parameters as `DataClient.use` calls do:

- `fun <T> computeData(factory: () -> T, stack: ItemStack, computation: (T) -> Unit) where T : CustomData`
- `fun computeData(stack: ItemStack, specification: Specification, computation: (DataCompound) -> Unit)`
- `fun <T> computeData(stack: ItemStack, specification: Specification, link: DataLink, instance: T, computation: (T) -> Unit)`

### `DataLink`s

Normally, links are created like this:
```kotlin
val MY_LINK = DataLink.create(MyType::class.java)
```

But the `::class.java` part looks ugly, so the `kotlinx` module introduces extensions to make it easier.

You can now create a `DataLink` instance by passing a reified generic and no class parameters will be required:
```kotlin
val MY_LINK = generateDataLink<MyType>()
```

Most of the time, you need to use the `DataLink` instance a lot and calling `generateDataLink` every time can be expensive.\
To solve this issue, you can cache the instance in a property like shown above.

Although, the `kotlinx` module has another extension, `getOrCreateDataLink`, that implements simple `Map`-based caching for you:
```kotlin
// The first time, the instance will be generated and put into cache for later use
getOrCreateDataLink<MyType>() /* do something with it */

// Afterwards, it will simply be fetched from cache without any expensive computations necessary
getOrCreateDataLink<MyType>() /* do something else, I guess? */
```

### `Specification`s

To generate `Specification`s without passing in any classes (like with `DataLink`s), use this extension:
```kotlin
val MY_SPEC = generateSpecification<MyType>()
```

The same caching method is also available for `Specification`s:
```kotlin
// make as much calls as you need, without any performance implications
getOrCreateSpecification<MyType>() /* do stuff */
```

Although, some may prefer using the builder-method of creating `Specification`s instead of reflection.

For that case, the `kotlinx` module adds a flexible **Specification DSL**!\
Here's an example that demonstrates most of the features:
```kotlin
// create a global scope
val MY_SPEC = specification("MySpec") {
    // add some primitives
    int("myInt")
    float("myFloat")
    bool("myBool")

    // the special UUID type is supported, too!
    uuid("myUuid")

    // some arrays, too
    longArray("myLongArray")
    intArray("myIntArray")
    byteArray("whyNotAStringBro")

    // create a specification inside a specification
    child("myNestedSpec") {
        // some more types, nested
        int("anotherInt")
        float("anotherFloat")
        
        // you can nest specifications as much as you want
        child("yetAnotherSpec") {
            // two levels of nesting!
            int("buriedInt")
        }
    }
}
```

### `TypeSerializer`s

Usually, to create a `TypeSerializer` you'd want to inherit from the class and define the methods, which is a perfectly valid method,\
but the `kotlinx` module provides an alternative to it: the **TypeSerializer DSL**!

Here's an example of a `TypeSerializer` for byte arrays:
```kotlin
// create the scope
val byteArrayTypeSerializer = typeSerializer<ByteArray> {
    // define your method for reading
    onRead { key, nbtCompound ->
        // safety measures, why not?
        if (!nbtCompound.contains(key)) {
            return@onRead byteArrayOf()
        }

        // you can read the value guaranteed now
        return@onRead nbtCompound.getByteArray(key)
    }

    // define your method for writing
    onWrite { key, nbtCompound, value ->
        // use a built-in method
        // you can define more complex logic for stuff like Lists, Maps, Sets etc.
        nbtCompound.putByteArray(key, value)
    }
}
```

There is also a utility top-level function `registerSerializer` that acts as a wrapper for `SerializerRegistry.register`, but\
accepts a reified generic parameter, from which it can get a Java Class without any boilerplate required:

```kotlin
// say we want to register our byte array type serializer from the previous example, so the reflection methods can get to know
// about its existence
registerSerializer<ByteArray>(byteArrayTypeSerializer)
```

### Other utilities

There are extension operator overloads for `DataCompound` that allow getting & setting values with a Kotlin-friendly indexer syntax:

```kotlin
// get some value
val value = dataCompound["key"]
// set some value
dataCompound["key"] = "value"
// these extensions work for all types, so the infinite amount of casting and `getInt` & `putInt` methods are no longer necessary
```

`clear` is an `NbtCompound` extension method that removes all entries from the compound.\
This is a highly **destructive** action, be careful!

```kotlin
myNbtCompound.clear()
```

`getOrCreateSubNbt` is another `NbtCompound` extension that helps work with sub-compounds:

```kotlin
val subNbt = nbt.getOrCreateSubNbt("MySubCompound")
```

There are also two `make` functions (inspired by `net.minecraft.util.Util.make`, but slightly tweaked for Kotlin) that aren't directly related to this library,\
but are still there if you really need them:

```kotlin
// Create a value with a lambda expression
val MY_HEAVILY_COMPUTED_INTEGER = make { 3 * 3 }
// Pass in the initial value and perform a computation on it
val MY_OVERCOMPLICATED_MAP = make(mutableMapOf()) { map ->
    map["a"] = "b"
    map["c"] = "d"
    map["e"] = "f"
}
```
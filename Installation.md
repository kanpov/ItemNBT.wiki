## Installation

This page describes how you can install and use ItemNBT3 in your mod.

### Steps

#### Property

To indicate what exact version of the library we're using as a constant, we'll add it as a _property_ in the `gradle.properties` file:

For 1.18.1 mods:

```properties
itemnbt_version=3.2
```

For 1.17 mods:

```properties
itemnbt_version=3.0
```

Minecraft version policy:

- Legacy Minecraft versions from 1.17 are **supported**
- Features from the newest Minecraft versions are **not backported**
- Legacy versions are maintained for a period of 6 months after the next version is released

Maintenance status:

| Version | Maintained | Developed | End-of-life date |
|-|-|-|-|
| 3.1+ | Yes | Yes | Not set |
| 3.0 | Yes | No | 2022-06-01 |
| 2.x | No | No | 2021-11-01 |
| 1.x | No | No | 2021-08-01 |

#### Maven repository

This library is not published on Maven Central, but in my [GitHub Pages site](https://github.com/RedGrapefruit09/RedGrapefruit09.github.io).\
This means we'll have to explicitly include that site's Maven repository so Gradle can find the library and actually download the artifacts.

Go to your `gradle.build` buildscript and add this:

```groovy
repositories { // the configurator for repositories
    maven { // define a new repository
        url = "https://redgrapefruit09.github.io/maven" // define the url
        content { // this block configures what exactly we can use from the repository
            includeGroup "com.redgrapefruit.itemnbt" // only require the library and nothing else
        }
    }
}
```

#### Dependency

Now that all of the prerequisites are all set up, we can include the library to our project as a _dependency_.\
Along with that, we're going to use [Fabric Loom](https://github.com/fabricmc/fabric-loom) to _bundle_ the library inside our mod so the end user
does not have to install it separately.

To do so, go to your `build.gradle` and add this right below your `repositories` configurator:

```groovy
dependencies { // the configurator for library dependencies
    modImplementation "com.redgrapefruit.itemnbt:itemnbt:${project.itemnbt_version}" // include as dependency
    include "com.redgrapefruit.itemnbt:itemnbt:${project.itemnbt_version}" // let Loom bundle it inside our mod
}
```

### Next

Now, rebuild your Gradle project and you're good to go! The library is now ready for usage.

The next logical step is to familiarize yourself with the serialization systems in the library. Go
 [here](https://github.com/RedGrapefruit09/ItemNBT/wiki/Serialization) to do that.
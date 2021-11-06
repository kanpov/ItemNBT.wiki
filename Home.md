# About

**WARNING**: This wiki has been written for the 2.x versions of the library. The 3.x rewrite is underway, meaning that most knowledge here will soon be outdated.

Welcome to the ItemNBT wiki!\
Here you can find full tutorials, documentation and resources for this library.

Let's get started!

## Installation

Your Fabric mods are powered by the [Gradle buildsystem](https://gradle.org) and the [Fabric Loom plugin](https://github.com/FabricMC/fabric-loom),
which adds support for FabricMC modding.

This means you'll have to add ItemNBT as a Gradle dependency in order to use it inside of your projects.

#### Property

First, go to your `gradle.properties` and put this at the bottom:

```properties
itemnbt_version=2.1
```

This will correspond to the version of ItemNBT that your mod will be using. The latest version is 2.1.

#### Repository

Now, in order to include the library, the buildsystem needs to know where to get it.\
ItemNBT is hosted on [my Maven repository](https://github.com/RedGrapefruit09/Maven), so we'll have to include it.

Put this in your `build.gradle` before the `dependencies {}` block:

```groovy
repositories {
    maven {
        url = "https://raw.githubusercontent.com/RedGrapefruit09/Maven/master" // the URL to the repository
        content {
            includeGroup "com.redgrapefruit.itemnbt" // This will specifically include the ItemNBT group from the repository
        }
    }
}
```

#### Dependency

Now we'll have to link ItemNBT to the project.

Put this in your `dependencies {}` block, at the very end:

```groovy
    // This will link ItemNBT to the project
    modImplementation "com.redgrapefruit.itemnbt:itemnbt:${project.itemnbt_version}"
    // This will bundle ItemNBT with your mod so the users don't have to install the library's artifact separately
    include "com.redgrapefruit.itemnbt:itemnbt:${project.itemnbt_version}"
```

You should be good to go now!

## Using the library

Now that you've installed the library, let's start actually using it!

1. [Adding Simple Data](https://github.com/RedGrapefruit09/ItemNBT/wiki/Adding-simple-data) - start over here
## Upcoming features

A list of in-development/planned shiny things for future releases of the library.

### v3.3

- **V2 Serialization Format**: metadata support, backwards compatible with V1 data _*_
- `TypeSerializer`s => `FieldSerializer`s
- `FieldSerializer` overhaul: metadata API, porting API, IDs and more
- **Collection serializers** for `Map`s, `List`s and `Set`s utilizing the features of the V2 format

_*_ all built-in serializers and decomposition features will be backwards compatible, but custom serializers can override the `compatibleWithV1()` method to specify that their data is incompatible with its V1 representation. This is not recommended to do!

### v3.4 (SNAPSHOT)

- **LSS rewrite** to be a 2-layer system instead of a 3-layer one for performance
- NBT name processors

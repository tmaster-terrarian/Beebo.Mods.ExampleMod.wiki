There are currently two types of Code Mod:
- [[Standard Mod]]
- Library-Only

A Library-Only Mod is like a Standard mod but it lacks a `Mod` class and root `dll`. For this kind of mod you put your libraries in the `lib` folder of your mod's folder, and it requires an additional `mod.json` file to load properly (this way a library can still define dependencies and incompatibilities, as well as a GUID). See [`ModJson.cs`](https://github.com/tmaster-terrarian/Beebo/blob/main/Beebo/Mods/ModJson.cs) in the Beebo repository for the `mod.json` format reference. Json naming convention uses `lower_snake_case` formatting.

The built-in mod `coremods` is a good example of a library-only mod:

```json
{
    "guid": "coremods",
    "name": "Core Mods",
    "version": "1.0.0"
}
```
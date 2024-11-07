There are currently two types of Code Mod:
- [[Standard Mod]]
- Library-Only

A library-only mod is like a Standard mod but it lacks a `Mod` class and root `dll`. For this kind of mod you put your libraries in the `lib` folder of your mod's folder, and it requires an additional `mod.json` file to load properly (this way a library can still define dependencies and incompatibilities, as well as a GUID). See [`ModJson.cs`](https://github.com/tmaster-terrarian/Beebo/blob/main/Beebo/Mods/ModJson.cs) in the Beebo repository for the `mod.json` format reference. Json naming convention uses `lower_snake_case` formatting.

The built-in mod `coremods` is a good example of a library-only mod's `mod.json` file:

```json
{
    "guid": "coremods",
    "name": "Core Mods",
    "version": "1.0.0"
}
```

Example of a standard mod:

![image](https://github.com/user-attachments/assets/44db13d9-60b2-45eb-b20a-c3d531763f75)

Example of a library-only mod:

![image](https://github.com/user-attachments/assets/540a37a9-b344-45f5-b146-9235f2e36db4)


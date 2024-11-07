A standard mod is a mod that contains a root `dll` with a class that inherits from `Mod` defined in it.

# Prerequisites
- This guide assumes that you are familiar with C# code and can work in a non-visual editor comfortably. There is no fancy game engine editor interface here.
  - Knowing how to work with the Jelly engine will help but it's not essential. [TODO (2024-11-6): make a wiki for Jelly]
- You must have the **.NET 8.0** sdk installed to work with Beebo's code. You can get it [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
- Your preferred code editor. If you don't have a code editor (notepad doesn't count lol), I recommend [vscode](https://code.visualstudio.com/Download) with the [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp). You can also use [JetBrains Rider](https://www.jetbrains.com/rider/) as a nice alternative if you don't like vscode. The intellisense suggestions and code completions that both of the above editors provide are really nice features to have available.

# Setup
Create a repository on GitHub using this one as a template, or, if you don't like using GitHub you can clone it directly and just change the version control source or remove git entirely.

Use find and replace or other similar tools to change all occurrences of `ExampleMod` to `YourModNameWithNoSpaces`.

You'll need to get a copy of `Beebo.dll` and `mods/coremods/MMHOOK_Beebo.dll` from your install path for Beebo, and insert them into the same folder as `YourModNameWithNoSpaces.csproj`

Once that's done, open the project folder in your code editor to begin.

# Using the ExampleMod code
Most of the setup strongly resembles the Rain World Modding guide to making a BepInPlugin mod, which can be found [here](https://rainworldmodding.miraheze.org/wiki/BepInPlugins#Step_2.3_-_Setting_up_the_mod's_information) (starting from step 2.3).

# Testing Your Mod
Build the `.sln` or `.csproj` file with the command `dotnet build` in your terminal. Grab the `YourModNameWithNoSpaces.dll` file from `YourModNameWithNoSpaces/bin/Debug/net8.0/`, and place it into a folder with the same name as your mod's GUID in `<Beebo Install Path>/mods/`. In this case the resulting file structure should look like this:

    <Beebo Install Path>/
        mods/
            your_name.your_mod_guid/
                YourModNameWithNoSpaces.dll

When launching the game, you can check the `latest.log` file (in the same folder as `Beebo.dll`) to see if the mod loaded correctly.

Alternatively if you want to directly access console output then you can open your terminal in the Beebo install folder and run `dotnet Beebo.dll`. This will run the game in [`DEBUG`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives#conditional-compilation) mode and show console output in the terminal. If you are using vscode, the same works if you set up a launch configuration like the one for Beebo ([/.vscode/launch.json](https://github.com/tmaster-terrarian/Beebo/blob/main/.vscode/launch.json)) and change the path to an absolute path that points to your install location for Beebo.

# Note on Hooks and Load order
The load order of mods is deterministic. If you mod depends on another mod that hooks the same method as your mod does, your hook will always trigger after the one from the depended-on mod. To ensure this behavior is present without forcing people to install another mod that they don't actually need, you can use an `Optional` dependency instead of a `Required` one.

Additionally, Beebo uses a lot of namespaces to organize everything, so grabbing a hook can result in really long lines of code. It's a non-issue but can get annoying at times, which is why I recommended getting an editor with support for code suggestions.

# License
The code for the example mod is not licensed and can be used freely however you please. The code is provided "as-is" with no warranty or liability.
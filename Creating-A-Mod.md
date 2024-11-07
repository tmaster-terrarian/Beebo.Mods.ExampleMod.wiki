# Prerequisites
- This guide assumes that you are familiar with C# code and can work in a non-visual editor comfortably. There is no fancy game engine editor interface here.
  - Knowing how to work with the Jelly engine will help but it's not essential. [TODO (2024-11-6): make a wiki for Jelly]
- You must have the **.NET 8.0** sdk installed to work with Beebo's code. You can get it [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
- Your preferred code editor. If you don't have a code editor (notepad doesn't count lol), I recommend [vscode](https://code.visualstudio.com/Download) with the [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp). You can also use [JetBrains Rider](https://www.jetbrains.com/rider/) as a nice alternative if you don't like vscode. The intellisense suggestions and code completions that both of the above editors provide are really nice features to have available.

# Setup
Create a repository on GitHub using this one as a template, or, if you don't like using GitHub you can clone it directly and just change the version control source or remove git entirely.

Once that's done, open the project folder in your code editor.

# Using the ExampleMod code
Most of the setup strongly resembles the Rain World Modding guide to making BepInPlugin code mods, which can be found [here](https://rainworldmodding.miraheze.org/wiki/BepInPlugins#Step_2.3_-_Setting_up_the_mod's_information) (starting from step 2.3).

# Note on Hooks and Load order
The load order of mods and therefore hooks is deterministic. If you mod depends on another mod that hooks the same method as your mod does, your hook will always trigger after the one from the depended-on mod. To ensure this behavior is present without forcing people to install another mod that they don't actually need, you can use an `Optional` dependency instead of a `Required` one.

Additionally, Beebo uses a lot of namespaces to organize everything, so grabbing a hook can result in really long lines of code. It's a non-issue but can get annoying at times, which is why I recommended getting an editor with support for code suggestions.

# License
The code for the example mod is not licensed and can be used freely however you please. The code is provided "as-is" with no warranty or liability.
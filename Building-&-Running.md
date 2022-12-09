# Building

In order to build `Tile-Mapper`, .NET 7 SDK must be installed. You can find instructions [here](https://dotnet.microsoft.com/en-us/download/dotnet/7.0). Make sure to download the SDK, not the runtime.

To build first clone the repo to your local drive. Open a terminal/command prompt and navigate to `Tile-Mapper/src`. Here you can either run `dotnet build` or `dotnet run` as needed. To run the tests, go to the root `Tile-Mapper` folder and run `dotnet test`.

# Running

You must have the .NET 7 runtime installed on your system first (not needed if you have the .NET 7 SDK). You can download it [here](https://dotnet.microsoft.com/en-us/download/dotnet/7.0).

After the runtime is installed, download the release for your distribution [here](https://github.com/Gota7/Tile-Mapper/releases).

# Creating Release Build
Run `dotnet publish -p:PublishSingleFile=true` in the `Tile-Mapper/src` folder. The folder files are in is `Tile-Mapper/src/bin/net7.0/[Your Distribution]/publish`. Remember to delete the `.pdb` file.
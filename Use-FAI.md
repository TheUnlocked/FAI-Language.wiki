# .NET Core Implementation
## Without building it yourself
### Without .NET Core 2
Go to the [releases page](https://github.com/TheUnlocked/FAI-Language/releases) and download the version for your appropriate operating system. Then unzip the folder, find the executable (win: `FAILang.exe`, osx/linux: `FAILang`), and run it either by double-clicking it in your explorer or through the command line/terminal. This will open a REPL environment that you can write code in.

### With .NET Core 2
Go to the [releases page](https://github.com/TheUnlocked/FAI-Language/releases) and download `portable.zip`. Unzip the folder. Then call `dotnet /path/to/portable/FAILang.dll`, and a FAI REPL environment will open in the window.

## Building from source
_This section has not yet been written yet, but feel free to check out the [`dotnet publish`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) documentation if you want to build the FAI REPL yourself, or [`dotnet run`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-run) if you just want to run the REPL from source._ 
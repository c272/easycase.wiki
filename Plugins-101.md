## Introduction
All plugins in easyCase are C# class libraries that implement simple and broad interfaces, to give you as much flexibility as possible. These class libraries should be compiled for `.NET Framework 4.6.x`. Plugins are placed in the `easyCase\plugins\` directory relative to your main folder. So, if I created a plugin called "`YellowTheme`", here's what my file structure would look like:

```
- easyCase2
    - easyCase
        - plugins
            - YellowTheme.dll
        ...
    - easyCase.exe
```

## Creating a Simple Plugin

To create a new plugin, make a new project of type "Class Library (C#)" targeting .NET 4.6.x, and add the easyCase SDK as a reference. If you don't know how to do that, read [here.](https://github.com/c272/easycase/wiki/easyCase-SDK-Overview) After this, you need to create a class that implements `easyCaseSDK.IPlugin`.

All plugins must implement this interface to detail their name, version, and other metadata for the main program to read. Here's an example class which implements `IPlugin`:

```csharp
using easyCaseSDK;

public class YellowThemeInfo : IPlugin
{
    //The name of the plugin.
    public string Name { get; set; } = "Yellow Theme Plugin";

    //The version of the plugin , [M].[m].[s]
    public int MajorVersion { get; set; } = 1;
    public int MinorVersion { get; set; } = 0;
    public int SubVersion { get; set; } = 0;
}
```

At this point, your plugin works, and can be loaded into easyCase. If you compiled and copied it over, it would automatically load in. But that's no fun, since at the moment it does nothing. So, move onto [creating a simple plugin](https://github.com/c272/easycase/wiki/Creating-a-Simple-Plugin) to continue.
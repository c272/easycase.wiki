# Introduction
All plugins in easyCase are C# class libraries that implement simple and broad interfaces, to give you as much flexibility as possible. These class libraries should be compiled for `.NET Framework 4.6.x`. Plugins are placed in the `easyCase\plugins\` directory relative to your main folder. So, if I created a plugin called "`YellowTheme`", here's what my file structure would look like:

```
- easyCase2
    - easyCase
        ...
        - plugins
            - YellowTheme.dll
        ...
    - easyCase.exe
    ...
```
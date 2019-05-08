# Choosing the Plugin Type
If you have a plugin up and running (*eg. have a class that implements `easyCaseSDK.IPlugin`, if not read [here](https://github.com/c272/easycase/wiki/Plugins-101)*), you can choose one of two different routes. One option is to create a compiler plugin, which compiles for a certain casemaker, and the other is to create a theme.

Since this section is for simple plugins, I'll only show how to create a theme. Descriptions of plugins can be found in the wiki index, [here.](https://github.com/c272/easycase/wiki)

# Creating a Theme
To create a theme, again, you just need to implement an interface. The "themes" interface may change in the future, so this is just a guideline, however it will fundamentally work the same way, just selecting colours. First, make a class inheriting from `easyCaseSDK.IPluginTheme`.

```csharp
using easyCaseSDK;

public class YellowTheme : IPluginTheme
{
    ....
}
```

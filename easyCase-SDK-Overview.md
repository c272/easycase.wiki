# SDK Overview
This page gives a brief overview of what the SDK is, and how it can be installed and used.

## Overview and Installation
The easyCase SDK is made up of core components that are required for creating plugins for the main program. This includes the plugin interfaces, and core classes and types that are passed to plugins on runtime. To install the SDK, navigate to the [GitHub page,]() and download the latest DLL from the "Releases" tab. Alternatively, the DLL is included alongside the main program in the main directory, so it *can* be obtained from there, but this version may be behind or ahead of the current stable release, so it is strongly recommended to use the latest GitHub Releases build.

## Components
The important components that make up the SDK (as of writing) are:
```
<Core Types>
- Action
- Area
- Character
- Evidence
- PluginInfo
- PreviewFrame
- CompileTarget
...

<Interfaces>
- IPlugin
- IPluginCompiler
- IPluginSource
- IPluginTheme
...
```
The listed interfaces are the only way that a plugin can communicate with the main program, so must be implemented for a plugin to function.

## Usage
To use the SDK, simply include the DLL (`easyCaseSDK.dll`) in a **C# Class Library** project as a reference, and add the following at the top of your files:

`using easyCaseSDK;`

If Visual Studio complains about missing any dependencies (such as `System.Windows.Forms.Ribbon.dll`) you must obtain the latest build of those DLLs and include them as well. The required dependencies are listed on the [SDK dependencies wiki page.](https://github.com/c272/easycase/wiki/SDK-Dependencies)
## Saving
To save a project in easyCase, navigate to the file menu at the top of the screen, and click either the "Save" button. If you're saving for the first time after opening the program, it will prompt you with a folder selection screen, where you can either create a new folder for your project or select an existing project to save to.

_Please note that if you save to a new folder, that it will have to copy over a new instance of PWLib. This can take between 1 and 5 minutes, depending on the speed of your computer._

After this is done, you can exit the program and all data will be stored in a save file within your project folder, labeled "config.ezc". These ".ezc" files should not be changed under any circumstances, and will almost certainly corrupt your project if the variables are changed. As of easyCase 0.2.4, there is no corruption checker within the engine, so changing this file will have unexpected results within the editor, and may cause it to crash.

## Loading
Loading a project is done in much the same fashion as saving the project, in that you select the file menu, click "Load", and select a folder. This process usually takes under a second to complete, but if you're loading a particularly large project, it make take a few seconds to fully process the command. Once loaded, you should see the console populate with your project's EZC console output, and you can then edit the project. When saving, the program will then automatically save to that project folder.

If you experience any errors when saving or loading, please check the common errors page, found [here](). If the error still persists, you can contact me on Github [here](http://github.com/c272).
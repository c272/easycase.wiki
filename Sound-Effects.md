# Default SFX
There are several default SFX included within every easyCase project. Currently, they have to be accessed by typing the path from the root directory of your project to the SFX file into a dialogue box. For example, if you had a directory structure like this:

- Project Folder
  - PW
     - Sounds
        - coolsound.wav
  - easycase.hlsl
  - aige.exe
  etc.

You would go into the menu bar at the top inside "Sound", and click "Play SFX". Then, you would type in ```pw/sounds/coolsound.wav```, and it would select the sound for use at that point in the project. The same is true for custom sound effects, which are discussed below.

# Custom SFX
When you have some custom SFX ready, you need to meet the following specifications:
- The file is in ".wav" format.
- The file is >=0.5 seconds long.

If your file meets this criteria, place it somewhere inside your project folder, and then use the method described below to find the relative path.

If you had a directory structure like this:

- Project Folder
  - PW
     - CustomSounds
        - mycustomsound.wav
  - easycase.hlsl
  - aige.exe
  etc.

You would go into the menu bar at the top inside "Sound", and click "Play SFX". Then, you would type in ```pw/customsounds/mycustomsound.wav```, and it would select the sound for use at that point in the project.
If you experience any errors when using these features, please check the common errors page, found [here](). If the error still persists, you can contact me on Github [here](github.com/c272).
# Adding Music
If you want to add any piece of music to the project, the method is essentially identical to finding sound effects, as discussed in the Sound Effects article.
To add it properly, you need to find the path of your music relative to your project folder. This means that you cannot have music outside your project folder (For example, in C:\) added to your project. It needs to be in your project folder or lower. When you've placed your music within this folder, make sure it meets the following criteria:

- It's longer than 0.5 seconds.
- It's in the ".wav" format.

To find the relative location of your music, you can do the following:
If you had a directory structure like this:

- Project Folder
  - PW
     - MyMusic
        - mymusic.wav
  - easycase.hlsl
  - aige.exe
  etc.

You would go into the menu bar at the top inside "Sound", and click "Play SFX". Then, you would type in ```pw/mymusic/mymusic.wav```, and it would select the sound for use at that point in the project.
If you experience any errors when saving or loading, please check the common errors page, found [here](). If the error still persists, you can contact me on Github [here](github.com/c272).
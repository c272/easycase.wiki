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

# Stopping Music
Music, by default, loops until you stop it. (*Note: There is currently no way to alter music to play once. You can still achieve the same effect by using it as a "sound effect" rather than music, as sound effects only play once. See the [SFX article](https://github.com/c272/easycase/wiki/Sound-Effects) for more.*) When you want to stop music that's already playing, simple go into the "Sound" menu in the menu bar, and click "Stop Music". This will stop any currently looping music.

If you experience any errors when using these features, please check the common errors page, found [here](). If the error still persists, you can contact me on Github [here](github.com/c272).
## Adding Characters
To add characters into your game, in the "Action" box on the main menu, click "Add Char". You'll then be greeted with a long combo box, containing all the possible characters you can add into the game. Clicking on the arrow will reveal them all. Once you've picked the character you want to add to your scene, click "OK", and you'll see "`Added character ___`" appear in the console. You've now successfully added your chosen character to the console.

A few things happen when you add a new character.
1. The character is set as the "Current Character" (eg. the one on screen).
2. They are put in their default pose.
3. Their character files are loaded into RAM
4. The name box is set to the character's name.
5. Lip sync to the character is enabled.

So, when loading in a new character, consider these factors. Loading in characters can cause a small delay within your program, so it's best to load them in when they are required, and only load in the characters you actually need in your game.

After you've added the character, you can instantly start making them speak to the player character, without having to "Set Current Character".

## Posing Characters
Once you've added a character to the scene, you now also have the option to pose them. To do this, on the main menu, click the button under "Add Char", "Pose Char", which will bring up another combo box with all characters listed inside. Select the character you want to pose, and click "OK". This will bring up yet another combo box, with all that character's poses listed inside. Be careful, because some of these are "in-court" sprites, meaning they look extremely odd when used outside of court. If you're using a prosecutor or attorney character, check for the "ooc" (Out of Court) prefix before the pose so you know it's safe to use.

Once you click "OK" in that box, it will note in the console "`Posed char ____ as ____`". Posing your character in the scene triggers a few events, which are:
1. The character posed is set as the "Current Character".
2. The character posed has lip sync enabled.

That's all. If you're posing the character, the likelihood is that you want them as the current character, and this simply means you don't have to set current character before or after posing them.

## Setting Current Character
Setting the current character in game is now more of a legacy feature, and is only used as a quick way to set a character on screen in their default pose. To do this, select the "Current Char" button on the main menu, and select the character you wish to set on-screen from the combo box. When this is done, your character will be enabled on screen as their "normal" pose, and the console will output "`Set ____ as current character.`".

If you have any errors when using these functions, please check the common errors page, found [here](). After looking at that page, if none of the solutions work, feel free to contact me on Github [here](http://github.com/c272).
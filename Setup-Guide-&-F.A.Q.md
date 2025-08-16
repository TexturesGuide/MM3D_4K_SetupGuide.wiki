# Installation Instructions Part 1:

### If you're on Windows, Mac or Linux:
1. Manually download a 3ds emulator for your operating system. For various reasons I'm not going to tell you which one is the best or where to get one, but a simple search will grant you plenty of results. Once that's done, run the emulator and add your game rom directory to it so that the game appears in the games list.

2. Next, **copy ALL the files and subfolders** ("UI" "MAPS", "CHARACTERS" etc.) from the **0004000000125500** folder in the texture pack directory inside the _**user > load > textures**_ folder, into the **_custom textures directory_** for the game for your own region version, which you can access by opening up the emulator and right clicking on the game in the games list > "**Open Custom Textures Location**". This folder's name varies by region, and the numbers at the end define your region version. To clarify: ALL folders inside YOUR region version's folder MUST be copied over to ensure that everything will work properly, this includes the _**pack.json**_ file nested inside one of the folders inside the load folder itself. It's crucial, too.

You can tell which version you're using by the folder name of your custom textures directory;

**USA/NTSC Version = 0004000000125500**

**Japanese Version = 0004000000125400**

**PAL/European version = 0004000000125600**

**This is what the correct folder structure should look like after you've copied the files**, with the included **pack.json** as the example;

_[Emulator Directory]/Load/Textures/0004000000125X00/pack.json_

Here is a screenshot of the correct folder structure on Windows:
![](
![](https://i.imgur.com/pyVshXN.png)

3. Once the files have been copied over, make sure to enable "**Load Custom Textures**" in the **Graphics Settings > Advanced tab**, or else the custom textures won't load.

4. Next, set the "**Internal Resolution**" in the Graphics Settings to **a higher value than the default 1x** (start with 2x and increase from there, if it starts to lag lower the internal resolution again).

5. You must also make sure to _**DISABLE "Preload custom textures" in the emulator's Graphics Settings**_, since it's known to cause issues with custom textures and might cause stability problems or even crashes.

6. Lastly, you need to **bind your controller inside of the Controller Settings** (this differs depending on which controller you're using, so you need to set the bindings manually to which ever way fits your play-style the best. It's very easy to set this up in the input settings of most emulators, usually also with an "Auto Map" feature which binds the inputs automatically for you).

7. Enjoy!


IMPORTANT: If you want to bind the bottom touch screen to buttons on your controller, MAKE SURE to enable "Use button mapping" inside of the emulator Controls menu > Motion / Touch..., or else the bottom touch screen won't respond to any button inputs! That's it, enjoy!

**NO GAME ROM, EMULATORS OR GAME FILES ARE INCLUDED WITH THIS TEXTURE PACK. DO NOT ASK FOR THEM HERE OR ON DISCORD, OR YOU WILL BE MUTED.**


### For SteamDeck users:
The installation is slightly different, and there are two alternate ways to do it (one is a fair bit simpler than the other):


### Method #1- Using RetroDeck (might no longer work, but in case it works its the easiest method):
[Follow the instructions here](https://github.com/XargonWan/RetroDECK/wiki/) on how to install texture packs into RetroDeck (faster and simpler than installing manually). Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.


### Method #2-
The manual method: Go into desktop mode. First install a 3ds emulator manually (you will need to find and provide this yourself). If you installed an emulator using Flatpak or Emudeck, your directory will be located inside of ~/.var/app/org."emulatorname"."emulator"/data/"emulator-emu" - You must first [right click inside the emulator directory > Menu > Check the box for "Show Hidden Files"](https://i.imgur.com/NsIv3yl.jpg) or else you may not be able to access the emulator folder. This will make it possible to navigate to the necessary emulator folder. The rest of the installation is the same as for Linux/MacOS, which you can find above. Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.

​**IMPORTANT DISCLAIMER FOR EUROPEAN AND JAPANESE GAME VERSION USERS BELOW!**

## For Android users:

The process is very similar to that of Mac and Linux. First download the latest 3ds emulator version apk, install it on your device and try running your game rom in it to make sure everything is working before installing the texture pack itself. Next, download the 1080p version of the texture pack on your device (the 4K version might not work on some android devices) and extract it using any .zip unarchival app (some android versions have this feature built in, whilst some require a third party app to unzip .zip files). Once that is done, open the texture pack folder and navigate to the user > load > textures folder.

Next, copy the folder called "0004000000125500" to this location on your device; **_Internal Storage/"emulatorname"-emu/load/textures_**

​

Now finally, enable the "Load Custom Textures" option inside the emulator Graphics Settings. Then set the "Internal Resolution" in the Graphics Settings to a higher value than the default 1x (start with 2x and increase from there, if it starts to lag lower the internal resolution again). Also make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start. Then start the game. It should say "4K" on the title screen, that's how you know it's working. If you are playing the European or Japanese version of the game, follow the last bit of instructions below as well. Enjoy!


**IMPORTANT DISCLAIMER FOR EUROPEAN AND JAPANESE GAME VERSION USERS:**

**If you are playing the European (PAL) version of the game, you MUST rename the folder from 0004000000125500 to 0004000000125600 or else the custom textures won't display!**

Rename the folder to **00040000000D6E00** instead **_if_** you're playing the Japanese version.

​

# Installation Instructions Part 2:

**(Optional but highly recommended)**

 

You likely want to install the [Project Restoration mod](https://restoration.zora.re/), which fixes a lot of the problems with the 3DS remake and adds a bunch of quality of life features, which makes this the best version available by far in my opinion.

[It’s super easy to install, just follow the instructions here.](https://restoration.zora.re/hd-hud)

You might also want to use the **Majora's Mask Re-Orchestrated soundtrack** mod, which adds custom orchestrated renditions of the in-game music in very high quality! [You can download it for free from here.](https://github.com/TexturesGuide/MM-Re-Orchestrated-Soundtrack/wiki/MM-Re%E2%80%90Orchestrated-Soundtrack-1.5.0a)

## ​​Set a custom emulator icon (highly recommended):

You can easily replace the icon of any program you wish using a freeware tool called [ResourceHacker](https://www.angusj.com/resourcehacker/). It's old, and the website feels a bit sketchy, but the tool is clean and works really well. Simply start the tool and load the .exe you want to replace the icon for inside the tool, then navigate to the "Icon" folder, and right click the icon in the list (or several, if there are multiple). Select "replace icon" and select the icon (.ico, you can convert a .png into a .ico file for free using a plethora of free online tools out there) on your PC you want to use. Then save! Just because I'm cool like that, [here's an icon I've made myself you can use which has an appropriate theme](https://drive.google.com/drive/folders/17flbmD-ttUo0F6nMRs5yypOXp8Qa25Wy?usp=sharing).


_If you encounter any issues with the texture pack please post them on Discord!_
 

Enjoy!

## Optional - 60 FPS Support:
There is no way to get native 60 fps currently. However, its very easy to get interpolated 60 fps using Frame Generation, which will work on pretty much any AMD and NVIDIA GPU-equipped PC. There might be free tools out there that do this, but this paid tool is one that has been confirmed to work so far. You can download it from here [https://store.steampowered.com/app/993090/Lossless_Scaling/](https://store.steampowered.com/app/993090/Lossless_Scaling/)) and enable the Frame Generation option inside of the program. That's it! (More information about this can be found in the F.A.Q section down below)

## Optional - Install ReShade for advanced post processing and effects:
It is highly recommended that you install Reshade (The Vulkan version), since it will allow for much improved customization and further improved visuals and post processing in the game.

**NOTE: ReShade does NOT currently work if you have an AMD Graphics Card and you select the "Vulkan" version when installing due to a driver bug. You MUST select "DirectX 12" when installing ReShade if you're on AMD, or else it will crash on startup.**

**>>>>> WHATEVER YOU DO: DO NOT UPDATE RESHADE, EVEN WHEN IT ASKS YOU TO. THINGS WILL DEFINITELY BREAK IF YOU DO! <<<<<<<<<<**

> To install Reshade Vulkan, double click the included ReShade_Setup_Addon.exe and select your 3ds emulator .exe, wherever you have installed it. Then click "Next".

> Then, select "Vulkan" in the list of rendering APIs. OpenGL or DirectX will not work, as the emulators use Vulkan for their rendering.

> Click "Next" on the next pages and let it download and install the necessary shaders. This should only take a few seconds.

> Once it's done, click "Finish" and restart your emulator emulator. That's all you need to do!
- A "Reshade Press 8 to Configure Reshade" popup should appear in the top left corner when you start the game, that's how you know it's working. If pressing "8" does nothing, then it means Reshade has not been installed properly or its missing the preset configs included with the pack (Reshade.ini).

> With Reshade installed, you can press "8" on your keyboard at any time to open up the Reshade menu. There you can customise the look of the game to your heart's content!

> You can check / uncheck shaders in the list of available shaders in the "Home" tab. You can also select one of several included presets at the top, including one that looks 
> more like the original N64 version.
- By default, this will be the "HenrikoMagnifico_Ultra" shader preset.

> To edit specific shader parameters, you MUST disable "Performance Mode" in the bottom right corner of the Reshade menu. This will have a slight impact on performance, but it will let you customise every shader individually.
​
## How do I get the game rom?

No game assets, roms, keys, emulators or other associated files are distributed with this texture pack for legal reasons. You need to provide the game rom yourself if you wish to emulator the game. The conventionally legal way is to dump the game rom yourself from your own 3DS or 2DS console (you can easily find more information about this subject online).


# Troubleshooting & Frequently Asked Questions (F.A.Q):
​
## The game crashes on startup! ("A fatal error occured" or something similar to that)

This can occur for various reasons:

Generally, this error is most often caused by the save data folder being located too far into other folders, causing the character limit in Windows to get exceeded when the game is trying to load or save data. Try moving the whole texture pack folder out onto your desktop or some other folder close to the root drive and see if that fixes the issue!

If that doesn't fix the problem, or if you're not on Windows, and if you have the [Project Restoration mod](https://restoration.zora.re/) installed, try removing it and see if that fixes it. If it does fix it, try installing a different version of the mod and make sure that it is compatible with your game rom. If you're not sure, [read the mod instructions](https://restoration.zora.re/hd-hud) carefully again and re-install the mod.

* Check if “Preload Custom Textures” is enabled. If it is, try disabling it.

* If you’re using an NVIDIA Graphics Card, try updating your Graphics Card drivers through NVIDIA GeForce Experience.

* Try lowering the internal resolution in the Graphics Settings in the emulator.

* Try disabling “Load Custom Textures” in the Graphics Settings.

* **If you are using ReShade AND you have an AMD Graphics Card, that could also be the reason.** There appears to be be some kind of compatibility issue with Reshade and 3ds emulators at the moment, which results in games crashing whenever Reshade is installed. _**One workaround has been found**_ for this issue so far: You need to re-install ReShade, but this time select _**"DirectX11/12"**_ during the installation process instead of Vulkan when installing it. The emulator should still be set to use Vulkan in the graphics settings. This has been reported to fix the issue for some.

* If nothing else works, please get in contact with me either through [Patreon Private Messages](https://www.patreon.com/henrikomagnifico) or on [Discord](https://discord.gg/henriko-magnifico-official-discord-246959068298608640).

## How do I set up 60 FPS?

It is possible to display at 60 & 120 fps using [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/), a tool which can be bought on Steam (I'm not sponsored by them, but I like the tool). It can interpolate frames in-game to give the appearance of 60 fps or higher, without any of the drawbacks of a cheat code or patch. **There will be NO game breaking bugs or glitches using lossless scaling, as it's only active a post processing effect.**

**Here is some important information about using Lossless Scaling to get higher FPS:**

* **Artifacts may appear** when there is lots of sudden camera movements on screen.
* **The tool costs $6.99 on Steam** (a price worth paying in my opinion, since it works for any game)
* It is **only available on Windows**, and does not work on Linux or MacOS currently.
* **A somewhat modern GPU is required**, preferably an RTX or recent AMD GPU.

Whether or not it's worth getting is for you to decide! Of course, playing the game in it's intended frame rate is a perfectly good experience as well, so don't feel forced to use this tool to have a good time.

_Recommended settings in Lossless Scaling:_ [https://i.imgur.com/OsiagRd.png](https://i.imgur.com/OsiagRd.png)

**When Lossless Scaling is started, make sure that the "Scale" button is pressed and says "Upscaling" (when you press it it'll count down from 5 to 0, then start the effect).**

![](https://i.imgur.com/UUwEys9.png)

## Why is the game crashing / freezing on startup or after a while?

The most likely reason is because you have "Preload Custom Textures" enabled in the Graphics Settings. This feature is known to be unstable at times and can cause issues like freezing and crashes. Try disabling this feature if it's enabled and see if this fixes the problem.

​

## The shaders never finish compiling!

This is because ReShade does not yet properly support the "Seperate Windows" feature in the emulator, so unfortunately you are not yet able to use both ReShade and the seperate windows feature at the same time. Either disable / remove ReShade (delete the opengl32.dll file in the texture pack folder) or disable seperate windows in the emulator to fix the issue.

​

## How do I get motion controls / gyro for aiming?

The emulator supports gyro input and you can use it for aiming and so on, it's highly recommended! To enable it, you can use something like [DS4Windows](https://ds4-windows.com/) (if you are using a PS4 or PS5 controller) or [BetterJoyForCemu](https://github.com/Davidobot/BetterJoy/releases/tag/v7.1) (if you are using a Switch Joy-Con or Pro Controller) to enable a "UDP Server" (this option can be found inside the settings of DS4Windows, whilst BetterJoy already has this option enabled by default when you start the program. Just make sure it's running!). Simply enable it inside of DS4Windows in the "Settings" tab and then inside of the emulator Input Settings, click on "Motion / Touch..." and set the Motion Provider to CemuhookUDP. Then enter the appropriate port in the Port: section in the same window and click on "Test" to see if it worked. If it says "Success", it should work in-game! [See this screenshot for more details.](https://i.imgur.com/ZhyeKQa.png)

​

## Some textures are looking really weird / being replaced with other textures!

This is a known issue and is likely the result of a bug in emulator where custom textures don't load in at the correct locations if the amount of free memory is running low. The fix is surprisingly simple, just disable "Linear Filtering" inside of the emulator Graphics Settings and restart the game. Keep in mind that you should refrain from loading save states frequently, since it's prone to make the bug appear more frequently. You should only save and load the game through the in-game save system, if possible.

​

## Why is my game lagging a lot, even though my hardware should be enough? (I have an AMD graphics card/GPU)

This is likely the result of AMD's poor OpenGL drivers for windows that's causing the issues. Try disabling Hardware Shaders in Emulation>Configuration>Graphics>Advanced Tab and see if that makes an improvement!

​

## My game is crashing at seemingly random instances / when entering a new scene or area!

This is usually caused by your graphics card not supporting OpenGL 3.3, possibly due to outdated graphics drivers, or a corrupt disk shader cache. It can be fixed by simply opening up the emulator Graphics settings, go to the "Advanced" tab and uncheck "Use Disk Shader Cache". Next, go to the "Enhancements" tab in the emulator Graphics settings and set the active Post-Processing Shader to "none (builtin)".

​

## Why is the game freezing / hanging at the part in the beginning where Skull Kid steals Epona?

This is the result of an incompatibility between your game version and the version of the Project Restoration mod you have installed. Try uninstalling and installing a different version of the Project Restoration mod until it works! Also, remember to install the "[HD HUD](https://restoration.zora.re/hd-hud)" version of the mod, and not the regular version.

## Changelog:

2.0.0 (2024-01-01):

300+ new textures, covering most areas of the game. The largest update to the texture pack, so far!

It now uses the new custom texture format implemented by emulator developers, which is much more flexible and performant than the old system, and which supports many cool new features (including mip mapping, normal maps and more)

It also now uses Vulkan as the default graphics backend, which brings it's own set of improvements. OpenGL is still available, but Vulkan will be the recommended backend moving forward.

Quality and consistency has been greatly improved across the board.

Further improved Japanese translation textures thanks to work by Tomoki Sato ("LINK")!

Updated ReShade to their latest version

Updated Shader presets (Henriko Ultra 8.0 and N64 Style 3.0)

Many miscellaneous changes and improvements

​

1.7.0 (2023-07-01):

80+ new textures, with a primary focus on Clock Town, Snowhead and The Great Bay.

Various user interface upgrades, including updated character portraits for many characters.

Several new character textures for NPCs

Improved Japanese translation textures thanks to work by Tomoki Sato ("LINK")!

Updated ReShade to their latest version

Updated Shader presets (Henriko Ultra 7.0)

And many bug fixes, some crash fixes, optimizations and minor changes...

​

1.6.0 (2023-02-01):

170+ new textures! Many of which are completely remade from scratch. This includes both environment textures such as the ground, walls, stone tiles and bricks, wooden panels etc. It also includes many new interior textures, completely overhauling several locations such as the Trading Shop, Stock-Pot Inn and Mayor's Office in Clock Town. There are also new foliage textures, as well as enhanced textures for Link and his various accessories. Like previous updates, it helps it all comes together really nicely and makes the whole pack feel a lot more polished and complete.

Improved Japanese translation textures thanks to work by Tomoki Sato ("LINK")!

Updated ReShade (fixes many problems!)

Updated Shader presets (Henriko Ultra 6.0 and N64 Style 2.0!)

Absolutely crazy file size optimization gains! (Reducing the overall file sizes of the pack by a mind-blowing 250%!)

And many bug fixes, some crash fixes, optimizations and minor changes...

​

1.5.0 (2022-05-01):

300+ new textures! This update is the largest update ever to the texture pack and includes textures covering several areas, with a primary focus on Clock Town and the surrounding areas, character textures, user-interface upgrades and more! -It's a massive upgrade over the previous version!

New title screen textures + custom 3D render!

4 more songs from the Re-Orchestrated Project! (Optional)

Bug fixes, optimizations and minor changes.

​

1.4.0 (2022-03-01):

70+ new textures! This includes both environment textures like cliffs and grass in and around the Great Bay and Snowhead, new foliage textures, new textures for pressure switches and most notably all new textures for large parts of Ikana Canyon and Stone Tower.

9 more songs from the Re-Orchestrated Project! (Optional)

Many bug fixes and minor changes

Improved default controller profiles

​

1.3.1 (2021-08-16):

100+ new textures! (Many of these have been made completely from scratch, including walls, tree trunks, mossy ground, plants, leaves and more!)

Many miscellaneous textures including doors, stained glass, torches, statues, bridges, fence posts, clay pots, Majora's Mask itself and many more.

More songs from the Re-Orchestarted projects! Over 10 songs are now part of the pack, including the middle boss theme, Kotake & Koume's theme, Wagon to Town, several sound effects like the "item get" sound effect and the "heart piece" sound effects and more. Many more songs are getting added in future updates, so stay tuned! And of course, if you just want to listen to the Re-Orchestrated soundtrack [you can always find it on the most popular streaming services like Spotify, Apple Music, YouTube Music etc.](https://open.spotify.com/playlist/4nFSYN6IlH2FHR2sIyY448)

Fully automated installation (and uninstallation) of both Project Restoration and the Re-Orchestrated Soundtrack!

​

1.3.0 (2021-04-16):

The largest update yet!

Over 320 new 4K textures, with many made completely from scratch!

Textures covering previously neglected areas like the Great Bay, Clock Town sewers. Romani Ranch etc. have received complete makeovers!

7 custom re-orchestrated songs are now included as part of the game soundtrack in-game by default, orchestrated by myself! These songs are part of the [Zelda: Majora's Mask Re-Orchestrated Project](https://www.youtube.com/watch?v=r1dw1_2r_-M&t=3s) and will eventually cover all the songs in the game, all 50 of the major tracks! [You can find more information about the project here.](https://www.youtube.com/watch?v=r1dw1_2r_-M&t=3s)

!Improved user interface quality, with large parts of the UI being remade from scratch in 4K!

Updated shaders and tone mapping

Anti Aliasing!

Improved depth buffer support, now works on all monitor resolutions (instructions are included for more details, please [watch the video on how to use the depth buffer effects in OOT3D4K here-](https://www.youtube.com/watch?v=lUvOt3O8-2U&t=3s) it works the same in MM3D4K!)

Simplified installation for MacOS + much improved installation instructions

Optimized performance and stability

​

1.2a (2020-12-26):

Fixed an issue where some textures wouldn't display properly.

Updated the default configuration to work with more kinds of setups.

Updated the font for other languages than English.

Changed the controller scheme to be more comfortable.

​

1.2 (2020-12-20):

This update is the largest update made to the texture pack so far and includes over 300 new 4K textures.

An updated user interface and crystal clear custom text for all messages in the game.

This update is also the first version to implement ReShade support which means there are nice new visual enhancements present like bloom, tone mapping and coming soon; ambient occlusion, depth of field and even ray traced global illumination!

The installation process has also been vastly simplified and is now close to one-click-and-play, with minimal effort required of the player to set it up and start playing.

This version also supports the Project Restoration mod, which reverts some of the annoying changes made in the 3DS remake to ensure you get to experience Majora’s Mask the best way possible! The ReShade feature is still a work-in-progress and is in the alpha stages still. This means there are a few workarounds and it’s not perfect by any means. Please let me know of any issues you experience while using ReShade in Majora’s Mask 3D!

Other changes include updated UI elements like the various action prompts that appear on the screen in the bottom right corner, an improved controller scheme, various optimizations and more.

​

1.1.1 (2020-05-21):

Over 200 new textures!

New textures for the following:

Gyorg

The Giant Turtle

The Giants

Odolwa

Trees and wood

Many characters

Various masks, like the Bremen Mask and theMask of Truth

Chickens

Deku Plants

Clover

Tall Grass

Vines

Bark

Snowy Trees

Skull Kid Clothes

Rock and Brick Walls

Doors
… and many more!

​

1.1.0 (2020-04-27):

Over 500 new textures! Massive release.

New 4K option added, doubled resolution! (Warning: Large file size, 11.7GB!)

Fixed the infamous corruption bug once and for all.

New textures for the following:

Many types of grass, flowers, weeds

Trees, leaves and bushes

Different types of wood, logs, bark, sticks and planks

Various kinds of bricks, stone walls, murals

Rocks, cliff walls

Paths, gravel, dirt

Grass, moss

Skin texture (on NPCs)

Improved player textures (Hylian, Deku, Goron and Zora form)

Misc. items (feather and quill, wall mounted masks, carpet, player masks)

HD title screen

HD text (now in 4K!)

​

1.0 (2019-11-27):

 Initial release.
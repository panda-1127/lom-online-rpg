# LOM online RPG

**NEWS:** I have used AI to fix allot of code, and converted the code into Javascript ES6 Modules. Allot of work has been done, soon I will add more features.

LOM is a free browser MMORPG inspired by Secret of Mana and classic Zelda, playable instantly with friends and powered by an open-source JavaScript engine.

🎮 Play instantly in your browser

⚔️ Real-time multiplayer combat

📱 Android version available

🌍 Persistent online world

🛠️ Open-source JavaScript MMORPG engine

**LOM** is a free-to-play 2D Overhead Multiplayer Online Role Playing Game (MORPG) along the style of early SNES Zelda and Secret of Mana series. The client and server code is Open Source and the media content has mixed licensing. It runs in your browser with no download required and in the Google Play Store. It was originally based off the BrowserQuest Game Engine and Asky BrowserQuest extended engine and now uses it own Game Engine that also uses PixiJS for WebGL Graphics, and HTML/JS/CSS for the various game dialogue Screens.

## PLAY FREE IN YOUR BROWSER NO DOWNLOAD REQUIRED:
https://www.landofmana.com/play/index.html

## ANDROID RELEASE ON MOBILES, TABLETS AND SMART TV/BOXES (WITH A GAME CONTROLLER):
https://play.google.com/store/apps/details?id=com.retrorpgonline2

## FEATURES:
* The game uses Pixi-JS 3D, and is optimized to work on lower spec GPU's and consume less power.
* Game is online and many people can play on the Server at once.
* A real-time like battle system, power up to deal maximum damage, and avoid enemy attacks by moving away.
* An Inventory system, Equip armor and weapons at level 10 onwards.
* Quest NPC's to take on various quests (will make some more diverse and scripted ones in future).
* NPC Shops to buy various consumables and basic Weapons and Armor.
* Auction House to sell or buy items listed by players.
* Enchant your weapons and armor to make them more powerful.
* Bank system to store items should your inventory get full.
* Change your avatars appearance with paid gems (not yet enabled).
* PvP combat is enabled at level 20 onwards, when you reach that level expect chaos.
* Player stat system that occurs at level 10, distribute the points how you want to make your character more unique.
* Skill system that is still a work in progress.
* A sectional map system that enables larger maps and they will be auto-generated in future.

## INSTRUCTIONS:
* To Move you can can click on the Map, or use the arrow keys.
* To Attack mouse click on the Monster or get within attack range and press Space bar.
* To cycle through targets use keys T to target the closest Character or Y to reverse target.
* Keys 1-4 for Skill Shortcuts.
* Keys 5-8 for Consumables.

## JOYPAD SUPPORT:
* It should have limited support for Game Controllers.
* DPAD - Move Character.
* Down Button to Attack.
* Left Button to Target.
* Top Button to activate Mouse Cursor the use DPAD.
* Right Button to mouse click.
* Hold Shoulder-Left Button then other Button A,B,X,Y to activate Skill shortcut.
* Hold Shoulder-Right Button then other Button A,B,X,Y to activate Consumables.

## HOST YOUR OWN SERVER
Simply git clone this repository.

### For Client:
Copy client directory to a http Server in the root directory, then to access in your browser enter http://localhost/client, for example.
If you need to change the Servers address, in client/config/config_build.js, then enter the IP address or hostname of your server and modify as needed.
If you change the IP address you might have to edit the CORS header in the client/index.html file to allow it to communicate with the server.

### Shared Directory
The client, gameserver, userserver all need to access the shared directory.
Either copy the shared directory into all 3 other sub-directories or create a directory links with:

Windows run: **link-shared-win.bat**

Linux run: **link-shared-linux.sh**

You will have to modify these files if you have different paths for your gameserver, userserver, and client.


## Linux Instructions for Servers:

### For Setup User Server:
```
sudo apt-get update
sudo apt-get install redis-server
```

### Run User Server:
```
sudo apt-get update
sudo apt-get install tmux
./userserver-linux.sh
```
Debug mode:
```
./userserver-inspect-linux.sh
```
To kill userserver enter in:
```
tmux kill-session -t rro2-user
```
### Run Game Server:
```
sudo apt-get update
sudo apt-get install tmux
./gameserver-linux.sh
```
Debug mode:
```
./gameserver-inspect-linux.sh
```
To kill gameserver enter in:
```
tmux kill-session -t rro2-game
```


## Windows Instructions for Servers:
Windows - For as a windows redis-server server download here: https://redis.io/download/

### Run User Server:
run userserver-win.bat

For debug mode run userserver-inspect-win.bat

If you need to exit the server do not close the window, switch to it then press Ctrl+C to exit cleanly so it saves to redis.

### Run Game Server:
run gameserver-win.bat

For debug mode run gameserver-inspect-win.bat

If you need to exit the server do not close the window, switch to it then press Ctrl+C to exit cleanly so it saves to redis.

### Compiling Source:
To compile client run:
```
cd client
npm run build
npm run css
```
To compile Game Server run:
```
cd gameserver
npm run build
```
To compile User Server run:
```
cd userserver
npm run build
```

## Terms and Conditions:
This software is provided as is, is a compiled and covered under MPL V2.0 and is copyright code and content to there respective owners.
You may not profit off the software without permission of the original authors, and content creators.
You may re-distribute the software unmodified, and the assets contained are copyright the original authors.

## COMMENTS:
* Game is in Alpha Stage.
* This does not reflect the final product and features will be added later on.
* Game Server wipes will only occur if there is significant disruption to Character data or the in-game economy due to exploits.
* Gems that are purchased will be logged and will always be added despite any data wipes.

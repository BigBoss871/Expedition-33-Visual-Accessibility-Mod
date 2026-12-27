E33 Visual Accessibility

A mod for Clair Obscur: Expedition 33, for blind and low vision players.
It reads the game with your screen reader, plays a sound before every enemy attack, and guides you through the main story.

Do not delete the .txt files in the mod folder. They keep your settings, the attack times the mod learned and your progress. To update, close the game and extract the new version over the old one.

WHAT IT DOES

Screen reader: reads the menus, battles, tutorials, prompts, items, shops, objectives, loading tips and lines without voice. It works with NVDA. If NVDA is not running, it uses the Windows voice.

Attack sounds: a sound plays before each enemy hit, so you can parry, dodge or jump by ear. Normal hits, jump attacks and dark (gradient) attacks have different sounds. Jump and dark attacks also have a warning before the sound.

Audio Glossary: in the menu of the mod you can listen to every sound and learn what it means.

Cutscene and dialogue sounds: a sound plays when a cutscene or a dialogue takes the control away from you, and another one when you can move again.

Guide: press one button and the camera turns to the way. It covers the main story from the Prologue to the end. It tells you about ropes, grapple points, climbing walls and Expedition Flags. You can also mark a place near you, like a chest, a person or a flag, and the button takes you there. The camera never turns by itself.

Sound navigation: an option to follow the way by ear. Every second, a sound comes from the side of the way: left or right. Turn the camera until it is in the middle, and walk. When the way is behind you, the sound is lower and duller. Choose one of 3 sounds, the time between them and the volume. It is off when you install the mod: press F8, then "Sound Navigation".

Menu in the game: press F8 to change the options, the volume of each sound, the controller buttons and all the keys of the mod. You can use the menu with the keyboard or the controller.


WHAT YOU NEED

The PC version of the game, with the text language set to English.
UE4SS 4.0.0 Experimental. The normal 3.x version was not tested.
https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest
A controller, or a keyboard and a mouse with side buttons. If your mouse has no side buttons, choose other keys in the menu (F8).
NVDA is recommended.

F8 opens the menu of the mod, also when you play with a controller. You can choose a controller button to open it. Some other keys of the mod need the keyboard.


INSTALL

1. Install UE4SS in Expedition 33\Sandfall\Binaries\Win64
2. Extract the zip of this mod into the same folder, Win64
3. Check that this file exists: Win64\ue4ss\Mods\E33_VisualAccessibility\enabled.txt
4. Start the game. You should hear "Expedition 33 Visual Accessibility", the version, and "loaded. F8 for the mod menu."

To update: close the game and extract the new version over the old one. Your settings are kept.
To remove the mod: delete the folder E33_VisualAccessibility.

You hear nothing? Smart App Control of Windows 11 may be blocking the file E33_VA_Core.dll. There is no speech and no sound while it is blocked.


FIRST STEPS

1. Press F8 and choose the same difficulty you play the game on: Story, Expeditioner or Expert. The option is "Attack sound timing, game difficulty". With the right one, the attack sounds play at the right time.
2. Controller: press B or Circle to follow the story. Keyboard: press Numpad 2.
3. Press B, Circle or the mouse forward button. The camera turns to the way.
4. Walk forward, and press it again to go on.

If somebody is in your way, press the button again. The mod says "Blocked. Camera turned left, walk forward". The camera has turned already, so only walk forward.


KEYBOARD AND MOUSE

Mouse forward button: turn the camera to the way to the marked place, or to the mission when nothing is marked.
Hold the mouse forward button: hear the direction and distance.
Mouse back button: direction and distance of the marked place, or of the mission when nothing is marked.
Numpad 2: follow the story. With a person as the target, press it twice for the next person.
Numpad 4 and 6: previous and next place near you.
Numpad 5: where the selected place is.
Numpad 1: change the kind of places (exits, flags, people, items...).
Numpad 3: change the kind of people or things.
Numpad 0: mark or unmark the selected place.
Numpad 8: go back the way you came.
Numpad 9: aim at a target that opens a locked chest.
Numpad minus: read the battle menu again.
F1: battle, the special mechanic of the character.
F2: battle, your character. In the skill tree, the skills connected to the selected one.
F3: battle, the enemies.
F4: objective.
F5: repeat the last speech.
F8: menu of the mod.


CONTROLLER

Circle or B: turn the camera to the way to the marked place, or to the mission when nothing is marked.
Hold Circle or B: hear the direction and distance.
D-pad left and right: previous and next place near you.
Hold D-pad left or right: previous and next kind of places (exits, flags, people, items...).
Hold R3 (press the right stick and hold it): mark or unmark the selected place.
D-pad up: aim at a target that opens a locked chest.
D-pad up in battle: the special mechanic of the character.
Hold D-pad up in battle: your character.
D-pad down in battle: the enemies.

DualSense and DualShock 4 touchpad:
Swipe left in battle: the special mechanic of the character.
Swipe down in battle: your character.
Swipe up in battle: the enemies.
Swipe right: turn the camera to the way.

The buttons of the guide work only when you walk around freely, never in battles, dialogues or menus.
To change the buttons and the swipes: F8, then "Controller buttons and touchpad swipes".


GOOD TO KNOW

Side areas and mini games have no recorded way, only the list of places near you.
The first sound of an attack that the mod does not know can be a little early or late. The mod learns it for the next time.
You can use your own sounds: put them in the sounds folder of the mod, with the same names.
There is a teleport for emergencies. It has no key, and it works only in camps. Read the warning in the README.txt of the mod folder before you use it.


PROBLEMS

Tell me what happened and send the file E33VA_log.txt from the mod folder.


CREDITS

UE4SS team.
NVDA Controller Client, by NV Access (LGPL 2.1).
Menu font: Atkinson Hyperlegible, by the Braille Institute (SIL Open Font License).

E33 Visual Accessibility

A mod for Clair Obscur: Expedition 33, for blind and low vision players. It reads the game with your screen reader, plays a sound before every enemy attack, and guides you through the main story, the optional areas and the Continent.


WHAT IT DOES

Screen reader: reads the menus, battles, tutorials, prompts, items, shops, objectives, loading tips and lines without voice. It works with NVDA. If NVDA is not running, it uses the Windows voice. In the menu of the mod, Verbosity can be More or Less. More also says the number of each place ("1 of 6") and tips about the buttons.

Attack sounds: a sound plays before each enemy hit, so you can parry, dodge or jump by ear. Normal hits, jump attacks and dark (gradient) attacks have different sounds. Jump and dark attacks also have a warning before the sound. Some attacks that are hard to hear have a louder sound. I tried to add both immersive and easy to distinguish sound effects. You can replace them with your own sound effects by overwriting them in the Sounds folder with the same names.

Audio Glossary: in the menu of the mod you can listen to every sound and learn what it means.

Cutscene and dialogue sounds: a sound plays when a cutscene or a dialogue takes the control away from you, and another one when you can move again. You can turn them off or change the volume in the menu of the mod.

Guide: press one button and the camera turns to the way. It covers the main story from the Prologue to the end. It tells you about ropes, grapple points, climbing walls and Expedition Flags. The camera never turns by itself, only when you aim with Automatic aim on. You can also mark a place near you: a chest, a person, a flag... The button then takes you to that place, and goes back to the mission when you arrive. If you leave the path of the story, the guide takes you back to it. In the Prologue it follows the best order to talk to people. When you finish the story, the mod tells you how to go on playing.

Optional areas and side quests: the guide knows the ground of each area. It leads you to chests, people and other places over ropes, climbing walls, grapple points, drops and jumps. When you enter an optional area, the mod says how many objectives are there, but not what they are. The side quests that you started are in the list, with what to do next. Not all the side quests of the game are there yet.

The Continent: the guide works on foot and with every way of travelling that you unlock during the story. It always leads you to your objective, no matter how far away you are. Places where you never were are "Unknown" until you come to their door.

Help with jumps: in some hard places, like narrow ways, moving platforms and gaps between pillars, you cannot walk off the edge, and you land on the next part. You can turn it off.

Chests and items on the way (experimental): an option for the main story. When a chest is near, the guide button leads you to it, and then back to the story. It is new and it can make mistakes. It is off when you install the mod: press Numpad dot, or D-pad down outside battles, to turn it on or off.

Locked chests: hold Aim and follow the ticks to the target. Another sound plays when the aim is on it: shoot. The mod says how many targets are left.

Weak points: some enemies have a weak point. In battle, hold Aim and follow the ticks to it. When the crosshair is on it, another sound plays and the mod says "Weak point": shoot. Some enemies have targets around them: the mod leads you to those too, and says how many are left.

Automatic aim: an option that helps you to aim, in battles and outside them. Aim assist: when you aim, the aim goes to a target and stays on it for 2 seconds, then you aim freely. Aim button: press a button while you aim, and the aim goes to the next target. Weak points come first. It is off when you install the mod: press F8, then Controls, "Automatic aim".

Important enemies: optional bosses are in the list of places as "Important enemy", without their names. The mod tells you when one is near, and warns you when it may be too strong for now.

Sound navigation: an option to follow the way by ear. Every second, a sound comes from the side of the way: left or right. Turn the camera until it is in the middle, and walk. When the way is behind you, the sound is lower and duller. Choose one of 3 sounds, the time between them and the volume. It is off when you install the mod: press F8, then "Sound Navigation".

Controller: you can use the guide, the battle information and the menu of the mod with a controller. With a DualSense or DualShock 4 you can also swipe on the touchpad. You can change all these buttons in the menu of the mod.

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
2. Download the zip of this mod from the Releases page and extract it into the same folder, Win64
3. Check that this file exists: Win64\ue4ss\Mods\E33_VisualAccessibility\enabled.txt
4. Start the game. You should hear "Expedition 33 Visual Accessibility 0.6.21 loaded. F8 for the mod menu."

To update: close the game and extract the new version over the old one. Your settings are kept.
To remove the mod: delete the folder E33_VisualAccessibility.

You hear nothing? Smart App Control of Windows 11 may be blocking the file E33_VA_Core.dll. There is no speech and no sound while it is blocked.


FIRST STEPS

1. Press F8 and choose the same difficulty you play the game on: Story, Expeditioner or Expert. The option is "Attack sound timing, game difficulty". With the right one, the attack sounds play at the right time.
2. Controller: press B or Circle to follow the story. Keyboard: press Numpad 2.
3. Press B, Circle or the mouse forward button. The camera turns to the way.
4. Walk forward, and press it again to go on.

If somebody is in your way, press the button again and it turns to the side. The mod says "Blocked. Camera turned left, walk forward". The camera has turned already, so only walk forward.


KEYBOARD AND MOUSE

Mouse forward button: turn the camera to the way to the marked place, or to the mission when nothing is marked.
Hold the mouse forward button: hear the direction and distance.
Mouse back button: direction and distance of the marked place, or of the mission when nothing is marked.
Numpad 2: follow the story. With a person as the target, press it twice for the next person.
Numpad 4 and 6: previous and next place near you.
Numpad 1: change the kind of places (items, people, bosses, exits...).
Numpad 0: mark or unmark the selected place.
Numpad 8: go back the way you came.
Numpad 9: in battle, who plays next.
Numpad star, or the mouse forward button, while you aim: aim at the next target (when Automatic aim is on Aim button).
Numpad minus: read the battle menu again.
F1: in battle, the special mechanic of the character.
F2: in battle, your character. In the skill tree, the skills connected to the selected one.
F3: in battle, the enemies.
F4: objective.
F5: repeat the last speech.
F8: menu of the mod.


CONTROLLER

Circle or B: turn the camera to the way to the marked place, or to the mission when nothing is marked.
Hold Circle or B: hear the direction and distance.
D-pad left and right: previous and next place near you.
Hold D-pad left or right: previous and next kind of places (items, people, bosses, exits...).
Hold R3 (press the right stick and hold it): mark or unmark the selected place.
D-pad up in battle: the special mechanic of the character.
Hold D-pad up in battle: your character.
D-pad down in battle: the enemies.
Hold D-pad down in battle: who plays next.
D-pad up while you aim: aim at the next target (when Automatic aim is on Aim button).

The buttons of the guide work only when you walk around freely, never in battles, dialogues or menus.


DUALSENSE AND DUALSHOCK 4 TOUCHPAD

Swipe left in battle: the special mechanic of the character.
Swipe down in battle: your character.
Swipe up in battle: the enemies.
Swipe right: turn the camera to the way.

To change the controller buttons and the swipes: F8, then "Controller buttons and touchpad swipes". Choose an action, press Enter or Cross, then press or hold the button on the controller.


GOOD TO KNOW

The guide does not know the way to every place yet. About 9 of 10 chests can be reached with it. For the others it says that it does not know the way.
Mini games have only the list of places near you.
The first sound of an attack that the mod does not know can be a little early or late. The mod learns it for the next time.
There is a teleport for emergencies. It has no key, and it works only in camps. Read the warning in the README.txt of the mod folder before you use it.


PROBLEMS

Open an issue on this page, tell me what happened and add the file E33VA_log.txt from the mod folder.


CREDITS

UE4SS team.
NVDA Controller Client, by NV Access (LGPL 2.1).
Menu font: Atkinson Hyperlegible, by the Braille Institute (SIL Open Font License).

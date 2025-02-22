Welcome to BBS mod Wiki! Here you can find additional technical information that isn't present in video tutorials or on Discord.

## What is BBS mod?

**BBS mod** is a Minecraft mod for Fabric `1.20.4` and `1.20.1` which aims to assist content creators in creating cinematic (machinimas) or roleplay videos. If you know about Blockbuster mod, think of BBS mod as Blockbuster mod's spiritual successor.

I don't have any plans to have compatibilities with other mods. If other mod crashes with **BBS mod**, or causes issues with other mod, or other mod causes issues with **BBS mod**, then _it is what it is_. The only mods that **BBS mod** is aimed to be compatible with are **Sodium** and **Iris**.

## Incompatible mods

Majority of these were reported by users. I haven't personally checked these, so keep that in mind.

* **OptiFabric**. Bone picker mechanism gets sabotaged for some reason when OptiFabric is installed.
* **Blur+**. Messes up preview in the film editor.
* **Dynamic FPS**. Flickers screen when Minecraft is out of focus.
* **TaCZ**. Interferes with actor control in the film editor, rendering WASD control useless. It also messes up with **Record Current Replay** keybind.
* **ResolutionControl+**. When resolution is changed, mobs will be shifted in a weird way in film editor's preview.
* **Legacy4J**. Messes up with form preview picker scrolling and GUI scale.
* **Effective**. Breaks film editor's preview in newer versions.

## Quirks with other mods

There are some quirks you might encounter when using BBS mod with other mods. Here are some known quirks:

* Whenever you use mob forms with **Entity Model Features** mod and resource packs, mob animations can appear as capped by frame rate, but they won't lag. This happens because player is far away from the mob. Move your character closer to the scene, or enable **Teleport player to camera** by right clicking **Teleport** icon and left clicking the top option.
* **Distant Horizons** has a visual glitch when entering the dashboard. Check this [video out for more information](https://youtu.be/lTq71MyML5I). Distant Horizons used to be broken in film editor preview prior to `1.2.1`.

## Incompatibility with Forge and Sinytra Connector

**IMPORTANT**: these bugs were resolved in BBS mod `1.2`.

***

Prior to version `1.2`, due to the way Sinytra Connector works, or possible skill issue on my part, BBS mod `1.20.1` build has following issues when used on Forge:

1. Actor control movement doesn't work in film editor.
2. Factory models like player models, MichaelCreeper_'s bendable models and eyes rigs don't work out of the box. BBS mod circumvents that by copying the files manually to `config/bbs/assets/models/player/...`, but if there will be any changes to those models, you'll have to remove those folders to update the files. Or manually grab the files from BBS mod's jar in `assets/bbs/assets/models/player/` and replace accordingly.
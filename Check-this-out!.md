This page contains a HUGE documentation regarding to BBS mod. Hidden features, stuff you should know, time codes to videos, etc. This is basically like a goldmine of information about BBS mod. I hope that you'll find it very useful!

All of this information should be up-to-date with latest version `1.5.5`. Some of the features **will not** work with older versions, obviously.

**ProTip™**: use `Ctrl + F` with a keyword to find what you are looking for.

# Installing

Video tutorial: https://youtu.be/O7g-el24Yq8

## Fabric

Install [Fabric loader](https://wiki.fabricmc.net/player:tutorials:start#installing_fabric_loader) for Minecraft `1.20.1` or `1.20.4`. Download Fabric API (for `1.20.4` [version](https://modrinth.com/mod/fabric-api/versions?g=1.20.4) or for `1.20.1` [version](https://modrinth.com/mod/fabric-api/versions?g=1.20.1)).

Launch Minecraft once with Fabric. If there is a label in the left bottom corner saying **Minecraft 1.20.4/Fabric (Modded)** in the main menu, then you installed it correctly! Close Minecraft. Download [BBS mod](https://modrinth.com/mod/bbs-mod/), and place it into `.minecraft/mods/` where Fabric is installed. That should be it!

Optifabric isn't supported by BBS mod. Use [Sodium](https://modrinth.com/mod/sodium/) and [Iris](https://modrinth.com/mod/iris/) to replace Optifine's optimization and shader pack features.

## Forge

BBS mod isn't natively supported on Forge, but you can run `1.20.1` version on Forge using [Sinytra mods](https://modrinth.com/organization/sinytra). Install Forge `1.20.1`, install all of the mods from [Sinytra organization](https://modrinth.com/organization/sinytra) (Connector, Forgefied API and Extras) for `1.20.1`, and then install [BBS mod](https://modrinth.com/mod/bbs-mod/) along side Sinytra mods. That should be it. 

Keep in mind that Sinytra mods **are incompatible with Optifine**, so you should use other mods like [Embeddium](https://modrinth.com/mod/embeddium) and [Oculus](https://modrinth.com/mod/oculus) to replace Optifine's optimization and shader pack features.

# Camera

* [Camera editor tutorial](https://youtu.be/V5rhDxHwlfY?si=1TOR3A1xByD4easm) — this tutorial fully covers camera editor at the moment it was released. Here is a breakdown of the tutorial with time codes:
    * [Flight mode](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=7s) — is a mode that lets you move the camera around in **Camera** and **Free** camera modes. You can left click and drag to tilt and pan (vertically and horizontally) the camera, middle mouse click and drag to change FOV, and right mouse click and drag to roll. Scrolling mouse wheel to change the speed.
    * [Clips management](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=198s) — this section covers how to manage clips: how to add, copy/paste, remove, move around, etc.
    * [Idle clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=476s) — statically places camera.
    * [Dolly clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=496s) — moves the camera in specific direction at given distance.
    * [Path clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=563s) — given multiple points, it will traverse the camera throughout all of these points given the interpolation.
    * [Keyframe clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=655s) — camera path can be edited through keyframes.
        * [`distance` track](https://www.youtube.com/watch?v=Cd332r4k_v8&t=724s) — this track allows you to move the camera in/out the direction where the camera looks, allowing you to create orbital like movement.
    * [Translate clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=753s) — relatively translates (position of) the camera. Toggle fields at the bottom allows you toggle the mode from relative to absolute, i.e. instead of adding the coordinate, it will replace the value.
    * [Angle clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=822s) — relatively offset the camera angles. Toggle fields at the bottom allows you toggle the mode from relative to absolute, i.e. instead of adding the angles.
    * [Drag clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=895s) — smooths out the movement.
    * [Shake clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1026s) — shakes the camera using sine/cosine. Toggles at the bottom allows you to choose which aspects of the camera shake will be applied to.
    * [Math clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1087s) — allows you to apply some math expression to selected aspects of the camera. You can see the syntax for math expressions [here](https://github.com/mchorse/aperture/wiki/Math-Expressions).
    * [Look clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1163s) — orient the camera toward a replay, block or forward.
    * [Orbit clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1227s) — attach the camera to a replay that lets you make camera orbit around the replay.
    * [Remapper clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1358s) — changes the way time applies to camera clips underneath remapper. 
    * [Audio clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1463s) — adds an audio track that can be heard and synchronized to.
    * [Subtitle clip](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1528s) — adds a text label that will be displayed on top.
    * [Envelopes](https://www.youtube.com/watch?v=V5rhDxHwlfY&t=1654s) — this mechanism allows you to transition between multiple clips. It works only on clips that modify camera position, and subtitle clip.
* [Tracker clip](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1296s) — this clip, developed by [Chryfi](https://github.com/chryfi), allows you to attach the camera to specific replay's body part and/or limb.
* [Curve clip](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1380s) — this clip allows you to animate sun rotation through keyframes.
    * [Shader curves](https://www.youtube.com/watch?v=EvXhA8Zn0zY&t=20s) — in addition to some tracks, whenever a shader pack is enabled (with Iris/Oculus mod present), its options can be animated via curve clip.
    * [Multi-track editing](https://www.youtube.com/watch?v=nz43HXMjxrQ) — since `1.5.1`, instead of creating multiple curve clips to manage different properties, multiple curves are available in a single curve clip's keyframe editor.
* [Dolly zoom clip](https://www.youtube.com/watch?v=36juXgd6lcM&t=1884s) — this clip allows vertigo effect in an easier way. The way it works is by animating the FOV in between, it also moves the camera so that the distance focus would be at the same scale. Finding the focus distance requires some trial and error, but overall it's relatively quick to pick optimal value.
* [Clip snapping](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1017s) — useful clips editor UX, while dragging around clips, you'll see that clips will snap to edges of other clips. This makes it easier to place clips. Holding `Alt` disables collision and snapping.

# Forms

**Form** is a thing in BBS mod that lets you change the appearance of something in BBS mod. Forms can be used in model blocks, entity selectors and films in order to change how a model block looks, what forms entities appear as, and what actors as replays you have in the film.

* [Everything you need to know about forms](https://www.youtube.com/watch?v=S_f_tKP34K8) — this tutorial fully covers forms' capabilities at BBS mod's launch. Most of the information is still relevant today. Here is a breakdown of features: 
    * [Model form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=29s) — this form lets you use models loaded by BBS mod as an appearance. It supports animation configuration, posing, changing color, etc.
    * [Billboard form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=197s) — this form is basically a quad that has a texture on it. You can crop it, translate and rotate UVs.
    * [Label form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=268s) — this form allows you to place text. There are additional options like adding a background and text shadow to it.
    * [Extruded form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=385s) — this form is similar to billboard form, but it has less feature, but it's 3D (extruded).
    * [Block form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=439s) — this form lets you use Minecraft blocks as appearances. You can pick a block, and edit its state, however, it doesn't work with liquids (like water and lava) and block entities (like chests, model blocks, etc.).
    * [Item form](https://www.youtube.com/watch?v=S_f_tKP34K8&t=537s) — this form lets you use Minecraft items as appearances. Beside picking an item, it lets you to change what kind of transform it uses from the resource pack. For better anchor point, check out anchor form demonstration below.
    * [Body part](https://www.youtube.com/watch?v=S_f_tKP34K8&t=583s) — forms offer a mechanism called body parts, which lets you attach forms to other forms. Every form can have body parts. It's extremely useful as you can combine multiple forms into one form, and save it later into user categories as a preset.
    * [Hitbox](https://www.youtube.com/watch?v=S_f_tKP34K8&t=750s) — you can setup and enable hitbox for the forms, which would let you change player's hitbox when morphed into this configured form.
    * [Hotkeys](https://www.youtube.com/watch?v=S_f_tKP34K8&t=800s) — finally, you can also add a single hotkey to the form that would let you quickly morph into it, when saved to recent or user form categories.
* [Mob form](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=19s) — mob form allows you to use mobs registered by Minecraft. Edit one of the mob forms, and pick any from the list. Majority of mobs should work, however, there is no guarantee that every one will work 100% correctly. Some may have missing animations, specific features, or they can even crash due to the way it works, or reads NBT data.
    * [Getting a mob form from a mob you're currently looking at](https://youtu.be/7XIcdkQMRMo?t=92) — if you need a mob form that isn't in the list, and you don't know what kind of NBT you need for the mob to appear in specific way, i.e. baby animals, mobs, or villagers, or Enderman holding specific block, you can use either `/bbs morph_entity` command and look at the entity, or look at the entity in the world, press `B` key to open morphing panel, and click on the T-posing character icon in the bottom right. Both will morph you into a mob form you're looking at... or will crash, if it's a problematic mob that doesn't play with mob form well.
* [Vanilla particle form](https://www.youtube.com/watch?v=36juXgd6lcM&t=711s) — this form allows you to spawn particles registered by Minecraft's particle system. Some particles that don't handle velocity correctly **might crash the game**. Particles are heavily influenced by their code, so options like velocity and scatter aren't guaranteed to affect the particles. Some particles (like `minecraft:bubble`) work only under specific conditions.
* [Anchor form demonstration](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=11s) — this form doesn't really do anything, besides being a placeholder for other forms to attach to. Due to the nature of forms and body parts, you can use it for your benefit to place a form that has weird pivot point and rotation into an anchor form, adjust the location of the form in the local space of the anchor form, and then you'll get a form that has way more comfortable conditions to work with!
* [User form categories](https://youtu.be/rBJKvb50zGA?t=485) — this section shows you how to create a user form category. In user form categories, you can save custom forms indefinitely. They are stored in `config/bbs/settings/forms/` as `.json` files. The name of the file denotes the order in which will show up in the form picker.

# Morphing

As opposed to forms, morphing is the mechanism in BBS mod that lets you take an appearance of a form. Morphing in BBS mod is pretty straightforward. Open the morphing panel with `B` key in the world, or open BBS mod's dashboard, click on morphing panel (chicken icon), and click on any of the forms in the list. There you go, you morphed into a form!

Beside morphing through the list, you can use `/bbs morph <player> [form_data]` command. However, with this approach, you can only do it through command blocks (`/give @s minecraft:command_block` and `/give @s minecraft:lever`), and you can generate a `/bbs morph` command by right clicking on any form in the form picker, and clicking **Copy /bbs morph command...**, then you can paste that command from you copy-paste buffer into command block, adjust the player target, and press the lever.

# Model blocks

Model blocks are blocks that lets you place forms in the world as a block. Beside that, they can also be picked up as decorative items.

* [Using model blocks](https://www.youtube.com/watch?v=9GfIJcKeoZI) — this tutorial is fully dedicated to showing how to use model blocks. Here is a breakdown of the tutorial:
    * [Getting a model block](https://www.youtube.com/watch?v=9GfIJcKeoZI&t=18s) — model block can be found in its own item category in creative inventory.
    * [Editing a model block](https://www.youtube.com/watch?v=9GfIJcKeoZI&t=30s) — this section shows how to work with model block's menu: you can fly around with the camera, pick model blocks from the list, or clicking them directly in the world, moving them with `Ctrl + G`, and showcase of the **Global** toggle, and what it does.
    * [Editing model block's item appearance](https://www.youtube.com/watch?v=9GfIJcKeoZI&t=142s) — model block's configuration can also be displayed when it's being held as an item. This section shows the editor that lets you configure transformations for the model block's item. 

# Models

* [Importing Blockbench models](https://www.youtube.com/watch?v=WcLZ5LKG0wE) — this tutorial is fully dedicated on how to import models into BBS mod. It's a part of the main tutorial series called BBS academy. Here is a breakdown of the time codes:
    * [Importing a static model with one texture and no animations](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=38s).
    * [Importing an animated model with one texture](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=136s).
    * [Setting up the head rotations for animated models](https://youtu.be/WcLZ5LKG0wE?t=230) — unfortunately, this process isn't automatic, so this section shows how to use `query.head_yaw` and `query.head_pitch` variables to make the character's head move. 
    * [Importing Chameleon mod models](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=281s) — you can get Chameleon models on [McHorse's Pub Discord server](https://discord.gg/qfxrqUF) in **#ch-models** channel. Keep in mind, that _Chameleon models_ are just **Bedrock** or **GeckoLib** format models consisting out of `.geo.json` and `.animation.json` files along side one texture!
    * [Importing `.vox` (MagicaVoxel) models](https://youtu.be/WcLZ5LKG0wE?t=356) — BBS mod also supports `.vox` models, but don't go too crazy with the amount of voxels. BBS mod doesn't have an optimization to render these fast, and due to the way Minecraft rendering works in newer versions, they don't support caching geometry on GPU, making OBJ and MagicaVoxel model rendering slow.
    * In the beginning of the video, I failed to mention why do you need **Texture stitcher** plugin. That plugin allows you to turn multiple textures in your model into one. If your model has multiple textures, by default, it won't load the texture correctly, but you can fix this by right clicking anywhere in the **Textures** section, and pick the last option with a label **Stitch all textures**, this will combine all textures into one, which you can export with the model to work in BBS mod.
* [OBJ and shape keys](https://www.youtube.com/watch?v=cLs9B3QE5eI) — this tutorial is dedicated to importing basic OBJ models and setting up shape keys for them. Here is a breakdown of the video:
    * **Limitations**: newer versions of Minecraft, starting with `1.14` or `1.17`, changed the way models are rendered, and now there is no way to cache models in order to speed up high-poly models rendering as opposed to `1.12.2` without breaking compatibility with essential mods like Sodium and Iris. For this exact reason, you have to keep vertex count in your models to a minimum. `1000` vertices should be the max until proper optimization will be found!
    * [Importing basic OBJ model](https://www.youtube.com/watch?v=cLs9B3QE5eI&t=105s) — for simple static models that have low poly count and a single texture, it's possible to import them into Blender, and then export the model as `.obj`. Disable **Materials**, because the `.mtl` file will not be accounted at all, and add the model's texture (it has to be a PNG), and that should be it!
    * [Setting up shape keys](https://www.youtube.com/watch?v=cLs9B3QE5eI&t=327s) — shape keys are the same OBJ model that has different position, UVs, and/or normal for the same model. Shape keys can't work if new vertices were added or removed. The won't work correctly also if the order of vertices was changed. They go to model's `shapes/` folder as `.obj` files.
    * [Setting up advanced shape keys with composite BBS model](https://www.youtube.com/watch?v=cLs9B3QE5eI&t=494s) — with OBJs models, it's also possible for attach OBJ parts to `.bbs.json` model. I.e. if you have a group called `bone`, and in the OBJ you exported some mesh as `bone`, that mesh from OBJ will be added as a mesh in BBS JSON model, meaning it could be have the same pivot point, and be animated through animations tab! Shape keys will be applied through the same mechanism as described in the previous section.
* [Converting `.geo.json` models into `.bbs.json`](https://youtu.be/dUkak8Tp2o8?t=504) — just for convenience to have models as a single file, you can convert a `.geo.json` model into `.bbs.json` format.
* [Emoticons/S&B](https://www.youtube.com/watch?v=36juXgd6lcM&t=840s) — `.bobj` models can be loaded into BBS mod since `1.2`, however, they are limited to have only one texture, mesh, and armature. BBS mod will reject model loading if there are more than one armature, but will load only the first mesh related to the sole armature!
* [Vanilla armor rendering](https://www.youtube.com/watch?v=36juXgd6lcM&t=1020s) — vanilla armor (including trims, but limited to armor, no elytra) can be seen rendered (worn) by default player models. This mechanism doesn't work with Emoticons models supplied by BBS mod.
* **Factory models** — a couple of models are included in BBS mod.
    * Player models — `64x64` Steve (`4`px wide arms) and Alex (`3`px wide arms) are included in BBS mod by default. 
    * [Bendable models](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=174s) — `MichaelCreeper_`'s models are just like player models, but they have elbows, knees, and body separation.
    * [Eyes rigs](https://youtu.be/x2xtP8ApAt0) — BBS mod comes with two eyes rigs: `2x2` and `2x1`.
    * Emoticons models — `.bobj` models from Emoticons mod with all of the emotes animations (but not props and particles).
* [Pose flipping](https://www.youtube.com/watch?v=36juXgd6lcM&t=1584s) — poses can be flipped by right clicking the pose list and clicking the ↔️ icon.
* [Pose overlay tracks](https://www.youtube.com/watch?v=Cd332r4k_v8&t=360s) — `pose_overlay` (and `transform_overlay`) were added to be able to animate in parallel multiple poses.

# Particles

BBS mod supports a subset of features of Bedrock particle format. You can also use either [Snowstorm particle editor](https://snowstorm.app/) or BBS mod's particle editor to create or edit particle effects.

* [Particle form tutorial](https://www.youtube.com/watch?v=V_Bf5kWo95I) — this tutorial shows how to import and use particles from Snowstorm. Here is breakdown:
    * [Importing with custom texture](https://www.youtube.com/watch?v=V_Bf5kWo95I&t=40s).
    * [Importing with default texture](https://www.youtube.com/watch?v=V_Bf5kWo95I&t=134s).
    * [`paused` keyframe track](https://www.youtube.com/watch?v=V_Bf5kWo95I&t=213s) — with `paused` keyframe track it's possible to control emission, whether it's playing or paused.
    * [`texture` keyframe trcak](https://www.youtube.com/watch?v=V_Bf5kWo95I&t=272s) — the texture for particles can be changed, unlike in Blockbuster mod.
    * [User emitter variables](https://www.youtube.com/watch?v=V_Bf5kWo95I&t=296s) — BBS mod offers exclusive `variable.emitter_user_1` through `variable.emitter_user_6` variables that can be animated in film editor's timeline, which can affect numerous particle and emitter fields that accept MoLang. This could be a quite powerful tool if used creatively!

Check out an [old Snowstorm guide](https://www.youtube.com/watch?v=J1Ub1tbO9gg), and a [Snowstorm class](https://www.youtube.com/watch?v=uSLLqF8hAuE) for more educational content about Bedrock particle system.

# Keyframes

* [Animating tutorial](https://youtu.be/5IcL8DbkA2Y) — this tutorial is dedicated to animating in BBS mod. It covers a ton of features regarding keyframes, but also demonstrates how to animate very basic scenes. Here is a breakdown of most important parts of tutorial:
    * [How keyframes work?](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=84s).
    * [Basic features to work with keyframes in BBS mod](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=135s) — this section shows how to manage keyframes: create, move, delete, copy/paste, duplicate, etc.
    * [Basic example by animating character wave](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=257s).
    * [How axes work?](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=385s) — axes are very helpful visual aid for animating. They help you quickly determine which sliders you need to use in order to translate, scale and rotate. 
    * [Animating with different tracks](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=655s) — with the way BBS mod implemented, its animation system is limited with the way tracks work, so this section shows you how to use different keyframe tracks in order to animate more efficiently.
    * [Animating bouncy slime](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=957s) — an example how to utilize all of the information you've learned before to animate a bouncy slime.
    * [Animating Polish cow](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=1238s) — this section shows how to animate a popular meme with all of the information you've learned before.
    * [Orbit camera](https://www.youtube.com/watch?v=5IcL8DbkA2Y&t=1683s) — orbit camera is a very useful tool that lets you use camera more efficiently to see different angles and select necessary limbs.
* [Floating point ticks](https://www.youtube.com/watch?v=36juXgd6lcM&t=1755s) — since `1.2`, animating keyframes allow also for placing keyframes in between ticks, giving you more control over timing, but also enhancing features like keyframe scaling (`V` keybind).
* [Animated textures keyframes](https://www.youtube.com/watch?v=NuE3Uwy7JDw) — this tutorial shows how to import a GIF with multiple frames, and then using `texture` track property to interpolate between frame numbers that has format `_NUMBER.png` (for example: `pixel_1.png`, `pixel_2.png`, etc.) between two keyframes. So given there are `10` frames as a sequence of PNGs like `house_1.png` through `house_10.png`, you can pick left keyframe as `house_1.png` and the right as `house_2.png`, and it would create an animation between these two keyframes (by animating `_1` to `_10`). Interpolations work there as well!
* [`anchor` keyframe track](https://www.youtube.com/watch?v=DyW6TYggpPU) — this tutorial shows how to use `anchor` keyframe to pick up, put down and hand object(s). It can be used for more things, but the main property is that it allows you to keyframe replay's attachment (i.e. to which replay does a replay attaches to).
    * [Translate option](https://www.youtube.com/watch?v=uz0_16Nay2c&t=187s) — this option allows you to attach to given target without applying scale or rotation.
    * [Scale option](https://www.youtube.com/watch?v=EvXhA8Zn0zY&t=267s) — this option allows you to attach to given target without scale. If **Translate** is enabled, this option will be ignored.
* [Keyframes column and left and right selection](https://youtu.be/I8XeBztXp5g?t=217) — by clicking while holding and `Alt` and `Shift`, you add to selection keyframes in a column. By pressing `Ctrl + ,` or `Ctrl + .`, you select all keyframes to the left, or to the right, respectively. Holding `Shift` with `Ctrl + ,` or `Ctrl + .` allows you to select only in the current track.
* [Keyframe tools](https://www.youtube.com/watch?v=QvhwKVSMMJE) — this clip showcases some useful tools in keyframe editor: Generating poses from Blockbench animation by right clicking the top `pose` track, scaling keyframes horizontally by pressing `V` and dragging mouse horizontally, stacking (duplicating) keyframes horizontally by pressing `B` and dragging mouse horizontally, applying pose properties to all selected keyframes, preview of currently selected clip, and jump between keyframes with `[` and `]`.
* [Fixating movement for poses](https://www.youtube.com/watch?v=udkzrtb9IPA&t=3286s) — with **Fix** option in the pose editor, you can fixate the movement. Putting `1` into the field fixates the movement, while `0` means no fixation. Numbers in between allow you to influence partially the fixation of the movement.
* [Spread keyframes](https://www.youtube.com/watch?v=36juXgd6lcM&t=1730s) — selecting keyframes and then pressing `Alt + B` will spread keyframes in between the earliest and the latest at equal distance.
* [Adjust values](https://www.youtube.com/watch?v=fekM19zp-NE&t=56s) — selected keyframes will be relatively adjusted by the value to the rightmost or leftmost keyframe. Works on multiple tracks!

## Presets

**[Presets](https://www.youtube.com/watch?v=36juXgd6lcM&t=596s)** is a mechanism in BBS mod that allows you to reuse certain parts of your work in future. Presets work in keyframe editor, clips editor, texture picker (right click the textbox), body parts and item editor when editing BBS gun.

# Film editor

* [Film editor](https://www.youtube.com/watch?v=udkzrtb9IPA) — this tutorial covers basics of the film editor. Here is the breakdown of the tutorial.
    * [Installing ffmpeg](https://www.youtube.com/watch?v=udkzrtb9IPA&t=21s) — `ffmpeg` is a utility program that makes it very easy to work with different media formats. `ffmpeg` is used by BBS mod to convert images downloaded from URL, media importers, and for video recording.
    * [UI layout](https://www.youtube.com/watch?v=udkzrtb9IPA&t=230s) — this section breaks down film editor's layout.
    * [Recording replays](https://www.youtube.com/watch?v=udkzrtb9IPA&t=649s) — following chapters cover how to manage replays and record characters in the film editor and outside in the world.
* [Onion skin](https://youtu.be/I8XeBztXp5g?t=18) — this feature is very useful for animating to see where the character is by showing semi-transparent ghosts of the replay. It's especially useful to view where the legs will be in order to place legs in the correct place when animating.
* [Pose and transform axes](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=558s) — when you edit a pose or a transform, you can see RGB lines. These lines represent where the X, Y and Z axes are. You can use that information to understand which translate, scale or rotate slider to adjust. `F8` can be used to toggle the axes, if they get in the way. In BBS mod's settings, you can change axes scale under **Appearance** category.
* **Viewport** — viewport is the part of the screen in the film editor that is responsible for previewing what you see from the camera's POV. On the bottom of the viewport, there are icons that do following stuff:
    * **Replays** — here you can manage replays (actors) and their properties.
    * [Onion skin](https://youtu.be/I8XeBztXp5g?t=18) — here you can access additional onion skin settings.
    * **Play/pause** — left clicking the icon, or pressing `Space`, toggles film's playback. Right clicking the icon gives you a couple of options:
        * **Play the film outside** — closes the camera editor and plays the film outside of the film panel in the world. 
        * **Freeze when paused** — allows you to toggle pause feature, that makes replays static during pause. **The upside**: it's easier to animate models. **The downside**: it's hard to work with particles.
    * **Teleport** — left clicking the icon teleports player entity to camera's current position. Right clicking the icon offers an option to enable film editor option that spam teleports the player entity to camera's position, which helps a bit with chunk loading.
    * **Toggle flight mode** — toggles flight mode. You can press `F` key to toggle flight mode with keyboard.
    * **Toggle control mode** — toggles actor control mode, which lets you control current replay with WASD, sneaking, jumping, sprinting and mouse. To exit actor control mode, press `H` key.
    * **Toggle orbit mode** — allows you to change the camera mode. Here are what every mode does:
        * **Camera** — places the camera according to what you have in the camera clip editor.
        * **Free** — lets you place and control the camera with flight mode wherever you want.
        * **Orbit** — lets you control the camera around the current replay without flight mode. Fligth mode can only be used to change the speed of the camera with scroll wheel. Holding `Z` and dragging middle mouse button allows you to orbit around the origin point of the replay. 
        * **First-person** — lets you to see from first-person POV of the replay (no HUD).
        * **Third-person (back)** — lets you to see from third-person from behind of the replay.
        * **Third-person (front)** — lets you to see from third-person from front of the replay.
    * **Record video** — left clicking starts video recording process. Right clicking the icon offers a couple of options:
        * **Take a screenshot** — makes a screenshot of current frame in the preview. The resolution of the screensot depends on the resolution set in Settings (left bottom icon) > Video recording > **Edit settings...** > Frame resolution.
        * **Open videos folder...** — opens the folder where videos will be exported to.
        * **Render audio (from audio clips)** — all audio clips in the film will be exported as a `.wav` into the videos folder.
        * **Reset replays upon recording** — toggles whether all of the replays will be recreated upon recording. Most of the time it's useful, because it resets the animations and particles, however, in rare cases, if the replay reset messes up with replays (for example there is some random jitter for a couple of frames, or in case with mob forms, there is a visible unpleasant reset), it's better to disable this option.
* **Looping** — pressing `L` key lets you enable toggle mode. You can check the bottom right corner for 🔄️ icon if looping is enabled. By default, looping will loop the playback of the currently selected clip. You can use `[` and `]` keys, or `Alt + LMB` and `Alt + RMB`, to set custom looping region. When looping is enabled, and there is a custom looping region, pressing **Record video** will record only what's in the custom looping region. You can reset custom looping region by pressing `[` and `]` simultaneously, or `Alt + MMD` (Middle Mouse Button).
* [Actor](https://www.youtube.com/watch?v=36juXgd6lcM&t=1094s) — enabling this toggle will result in replays being not just virtual entities, but actual entities that can be receive damage, and interact with the world (step on pressure plates, push other entities, emit light when torch held with LambDynamicLights mod, etc.). I would advise you against enabling this option when animating/recording your scene. It's best IMHO to enable it once you've finished the scene (recording and setting up the camera).
* [Recording outside from any tick](https://www.youtube.com/watch?v=36juXgd6lcM&t=1421s) — within the film editor, you can record the actor from any tick, but you're limited to plain action. If you want to record from any tick outside, move the timeline cursor to the tick, press `Ctrl + R`, then press `R` (or click the most right icon). Record the action, and then stop recording by pressing `Right Alt` or open back the film editor.
* [Filter tracks](https://www.youtube.com/watch?v=36juXgd6lcM&t=1516s) — right clicking the keyframe editor in film editor's replay editor, allows you to hide certain tracks that you don't need to see.
* [Multi-replay management](https://www.youtube.com/watch?v=fekM19zp-NE&t=173s) — multiple replays can be selected, and their properties can be edited at once. In addition to that:
    * [Offsetting replay's time](https://www.youtube.com/watch?v=fekM19zp-NE&t=333s) — selected replays' keyframes can be offset with a math expression.
    * [Processing replays](https://www.youtube.com/watch?v=fekM19zp-NE&t=333s) — individual replays' properties can be processed with a math expression.
    * [Pasting keyframes to multiple replays](https://www.youtube.com/watch?v=fekM19zp-NE&t=402s) — you can copy keyframes and paste them to multiple selected replays at current cursor.
    * [Inserting space](https://www.youtube.com/watch?v=fekM19zp-NE&t=527s) — empty space (gap between keyframes) can be inserted for selected replays. Note: it does nothing about the camera though.
* [Replay from a model block](https://www.youtube.com/watch?v=fekM19zp-NE&t=634s) — if you have a model block in the world, you can turn it into a replay with ease. One important detail: you have to remove or disable the model block in the world.
* [Record the microphone](https://www.youtube.com/watch?v=Cd332r4k_v8&t=780s) — BBS mod can record the default microphone (the one picked as default in OS's audio settings) and insert it as an audio clip.
* [Automatic keyframe insertion](https://www.youtube.com/watch?v=EvXhA8Zn0zY&t=508s) — enabling this option allows you to insert keyframes automatically (without having to press `I` for insertion) when you control the character.

# UI

UIs and menus have a ton of UX features! Some of them are apparent, and some of them are hidden... I'll try to cover all of the features that are available in the UI.

* [F9 keybind](https://youtu.be/rBJKvb50zGA?t=30) — `F9` keybind within BBS mod's menus allow you to toggle a panel that lets you see most of the available hot keys you can use! This way, you can see _hidden_ features available only through keybinds.
* [F6 utility panel](https://youtu.be/rBJKvb50zGA?t=77) — `F6` keybind opens a utility panel that has some useful features, like opening most important folders (`.minecraft`, models, and audio), reload certain aspects of BBS mod (like models, textures, audio, etc.), etc.
* [Track pad fields](https://youtu.be/rBJKvb50zGA?t=433) — these fields with, arrows on both sides, allow you to edit numerical fields with ease by left clicking, and dragging them horizontally. You can edit the values as text by clicking on the field, and typing out the desired value. `<` and `>` buttons allow you to increment the value, or **Up** and **Down** arrow keys to increment during typing. `Alt` and `Shift` keys allow you to weaken or amplify the edited value, respectively. `Ctrl` and left clicking the field allows you to round the value in the field. Pressing `-` when hovering cursor on the value allows you to negate it. Finally, you can evaluate math expressions while typing, see [this page](https://github.com/mchorse/aperture/wiki/Math-Expressions#operators) for all of the available functions and operations.
    * [Mouse wheel UX tweaks](https://www.youtube.com/watch?v=Cd332r4k_v8&t=964s) — with mouse wheel, you can adjust the values of a track pad field incrementally. By holding drag, and mouse wheeling, you can change the global amplitude value allowing you to have more precision in configuration. These can be turned off in BBS mod's settings.
* **Transformations fields** — these fields allow you edit translate, scale, and rotation. Right clicking the area allows you to copy, paste and reset the transform. 
    * [Uniform scaling in transforms](https://youtu.be/rBJKvb50zGA?t=211) — you can press `Space` key at the end of scale fields, or drag LMB and then RMB to edit all scale fields uniformly.
    * [Interactive editing for transform](https://youtu.be/rBJKvb50zGA?t=522) — you can press `G`. `S`, or `R` to enter interactive translate, scale or rotate mode, respectively. Pressing the same key again changes the axis in an order, i.e. `G` once is X axis, `G` again is Y axis, `G` again is Z axis, and `G` again. Pressing `X`, `Y` or `Z` allows you to select specific axis.
    * [Global/local translation modes](https://youtu.be/7XIcdkQMRMo?t=618) — by pressing translation icon, or right click and click **Switch to local**, you can enter local translation, which makes it easier positioning an object toward the rotation direction.
* **Texture picker** — this UI element allows you to select a texture from places BBS mod can load from. There are a couple of cool UX features that it offers.
    * [`Ctrl + F` finder](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1512s) — by pressing `Ctrl + F` in texture picker, you can see the list appear where you can see all available textures all at once. 
    * You can use arrows up and down to move the selection. Moving to the bottom or the top of the list, cycles to the top or the bottom. `Enter` can be pressed to confirm.
    * You can type letters when texture picker opened, and it will jump to the first entry in the list.
    * There are a couple of useful icons in the top right corner:
        * 📁 (folder icon) allows you to open the folder in which folder you're currently in.
        * ✏️ (pencil icon) allows you to quickly edit the texture.
            * [Reference texture editor](https://www.youtube.com/watch?v=uz0_16Nay2c&t=373s) — you can edit a second texture in the texture editor. This is useful when you want to edit the texture for the eyes rig, while having the skin texture as a reference.
            * [Flood fill](https://www.youtube.com/watch?v=EvXhA8Zn0zY&t=418s) — texture editor has flood fill and color replacement tool, which makes it easier to fill a certain area, or replace a certain color across the entire canvas.
    * URLs can be pasted into the text field to load a texture from internet. `ffmpeg` has to be install for this feature to work.
        * [Downloading textures from URL](https://www.youtube.com/watch?v=Cd332r4k_v8&t=1215s) — alternatively to pasting, you can directly download a texture from URL.
* **Pose editor** — in the model form editor, or `pose` track keyframe editor, you can see a list of limbs that are available for posing. However, right clicking that list opens a context menu that lets you manage poses. You can copy, paste, reset and save poses as a preset. List below `Name...` text field lets you pick poses that were previously saved. Poses are saved in `config/bbs/assets/models/MODEL_NAME/poses.json`. Similar mechanism is available for shape keys editor.

# Keybinds

You can find multiple BBS mod keybinds in `Options > Controls > Key Binds...`. Here is what they do:

* **Dashboard** (`0` key) — opens the main BBS mod screen where all of the editing magic happens!
* **Demorph** (`.` key) — removes form you are currently morphed into.
* **Model block editor** (`Home` key) — when you hold a model block, it opens an [editor](https://www.youtube.com/watch?v=9GfIJcKeoZI&t=142s) that lets you edit model block's item transforms and forms.
* **Open current replays** (`Right Shift` key) — opens film editor panel in the dashboard with replays list opened. It's equivalent of pressing `0` and then `Right Shift` when film editor panel is opened.
* **Open morphing menu** (`B` key) — opens morphing panel in the dashboard, which give you quick access to change your morphed form.
* **Play film** (`Right Control` key) — plays current film opened in film editor menu in the world.
* **Record current replay** (`Right Alt` key) — starts recording (with countdown) of player's actions and movement for currently selected replay in the film editor from start.
* **Record video** (`F4` key) — toggle video recording with tick synchronization in the world.
* [Teleport to current replay](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1628s) (`Y` key) — teleports to currently selected replay at the cursor in currently opened film in film editor.
* [Pause film](https://www.youtube.com/watch?v=Cd332r4k_v8&t=1111s) — pauses the currently playing scene (that was played with the **Play film** keybind).

## Server-client assets sync

[Video clip showcasing the feature in action](https://www.youtube.com/watch?v=7XIcdkQMRMo&t=1709s). To enable it on the server, execute `/bbs config tweaks.server_id "your_server_id"`. Make sure to come up with some unique ID, so it couldn't clast potentially with other people's servers. 

Shutdown the server, and upload to server's `config/bbs/assets/` folder the assets you want to be synchronized. These files will be sent to `config/bbs/server/your_server_id/` to every client when they log on, not every time though, only when they are changed on the server (there is a `.cache.json` file that keeps track of last modified dates). 

You can additionally pick one person to be able to change files on the server by executing `/bbs server asset_manager <player_username>`, and this person can press `F6 > Models` in dashboard, update files and the files will be updated.

This system doesn't show the progress of downloaded files, so be patient if you have files whose file size exceed 1MB! Beside that, this system doesn't protect your files from being stolen (by encrypting them for example)! This system **designed for private production servers** and not for public ones!

# Miscellaneous

Random features that don't specifically can be placed in a single category but useful to know about!

* [BBS gun](https://www.youtube.com/watch?v=36juXgd6lcM&t=8s) — it's an item that can shoot projectiles with custom configuration.
* [Color coding audio files](https://youtu.be/rBJKvb50zGA?t=337) — BBS mod has a panel, where you can pick an audio file located in `config/bbs/assets/audio/` folder, where you can color code the audio file with different colors. These color codes can be helpful to differentiate between different parts of the dialogue, if your audio track is to cluttered.
* [Making PBR textures for use with Iris/Oculus mod](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=124s) — this clip shows how to quickly setup a `_s.png` texture that would let you to define materials (like make parts of the texture shine) for a texture.
* [Motion blur without shaders via ffmpeg](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=329s) — this clip shows how you can configure BBS mod to add higher quality motion blur at the expense of render time. It also works without shaders!
* [Entity selectors](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=703s) — this clip shows a feature in BBS mod (that was also present in Metamorph) which allows you to target specific mobs to replace their appearance with a form.
* [Media conversion](https://www.youtube.com/watch?v=LWD-S5ckFeU) — BBS mod has a pretty neat feature where you can drag and drop certain file types onto Minecraft window when BBS mod's dashboard is opened, then BBS mod will do some processing to turn that data into something more suitable to work with. `ffmpeg` has to be install for this feature to work. This clip shows how BBS mod can convert different media formats. At the moment of writing this document, BBS mod `1.1` supports:
    * GIF to PNG sequence.
    * `.mp3`/`.mp4`/`.flac`/`.aiff` to `.wav`.
    * Any `.wav` to 16bit mono `.wav`.
    * Old `64x32` skins to new `64x64` skins as `.png`.
    * `.jpg` or `.jpeg` to `.png`.
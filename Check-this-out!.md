This page contains a HUGE documentation regarding to BBS mod. Hidden features, stuff you should know, time codes to videos, etc. This is basically like a goldmine of information about BBS mod. I hope that you'll find it very useful!

**ProTip™**: use `Ctrl + F` with a keyword to find what you are looking for.

# Forms

**Form** is a thing in BBS mod that lets you change the appearance of something in BBS mod. Forms can be used in model blocks, entity selectors and films in order to change how a model block looks, what forms entities appear as, and what actors as replays you have in the film.

* [Anchor form demonstration](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=11s) — this form doesn't really do anything, besides being a placeholder for other forms to attach to. Due to the nature of forms and body parts, you can use it for your benefit to place a form that has weird pivot point and rotation into an anchor form, adjust the location of the form in the local space of the anchor form, and then you'll get a form that has way more comfortable conditions to work with!
* [User form categories](https://youtu.be/rBJKvb50zGA?t=485) — this section shows you how to create a user form category. In user form categories, you can save custom forms indefinitely. They are stored in `config/bbs/settings/forms/` as `.json` files. The name of the file denotes the order in which will show up in the form picker.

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
    * [Importing Chameleon mod models](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=281s) — you can get Chameleon models on [McHorse's Pub Discord server](https://discord.gg/qfxrqUF) in **#ch-models** channel.
    * [Importing `.vox` (MagicaVoxel) models](https://youtu.be/WcLZ5LKG0wE?t=356) — BBS mod also supports `.vox` models, but don't go too crazy with the amount of voxels. BBS mod doesn't have an optimization to render these fast, and due to the way Minecraft rendering works in newer versions, they don't support caching geometry on GPU, making OBJ and MagicaVoxel model rendering slow.
    * In the beginning of the video, I failed to mention why do you need **Texture stitcher** plugin. That plugin allows you to turn multiple textures in your model into one. If your model has multiple textures, by default, it won't load the texture correctly, but you can fix this by right clicking anywhere in the **Textures** section, and pick the last option with a label **Stitch all textures**, this will combine all textures into one, which you can export with the model to work in BBS mod.
* [Converting `.geo.json` models into `.bbs.json`](https://youtu.be/dUkak8Tp2o8?t=504) — just for convenience to have models as a single file, you can convert a `.geo.json` model into `.bbs.json` format.

# Keyframes

* [Animated textures keyframes](https://www.youtube.com/watch?v=NuE3Uwy7JDw) - this tutorial shows how to import a GIF with multiple frames, and then using `texture` track property to interpolate between frame numbers that has format `_NUMBER.png` (for example: `pixel_1.png`, `pixel_2.png`, etc.) between two keyframes. So given there are `10` frames as a sequence of PNGs like `house_1.png` through `house_10.png`, you can pick left keyframe as `house_1.png` and the right as `house_2.png`, and it would create an animation between these two keyframes (by animating `_1` to `_10`). Interpolations work there as well!

# UI

UIs and menus have a ton of UX features! Some of them are apparent, and some of them are hidden... I'll try to cover all of the features that are available in the UI.

* [F9 keybind](https://youtu.be/rBJKvb50zGA?t=30) — `F9` keybind within BBS mod's menus allow you to toggle a panel that lets you see most of the available hot keys you can use! This way, you can see _hidden_ features available only through keybinds.
* [F6 utility panel](https://youtu.be/rBJKvb50zGA?t=77) — `F6` keybind opens a utility panel that has some useful features, like opening most important folders (`.minecraft`, models, and audio), reload certain aspects of BBS mod (like models, textures, audio, etc.), etc.
* [Uniform scaling in transforms](https://youtu.be/rBJKvb50zGA?t=211) — you can press `Space` key at the end of scale fields, or drag LMB and then RMB to edit all scale fields uniformly.
* [Track pad fields](https://youtu.be/rBJKvb50zGA?t=433) — these fields with, arrows on both sides, allow you to edit numerical fields with ease by left clicking, and dragging them horizontally. You can edit the values as text by clicking on the field, and typing out the desired value. `<` and `>` buttons allow you to increment the value, or **Up** and **Down** arrow keys to increment during typing. `Alt` and `Shift` keys allow you to weaken or amplify the edited value, respectively. `Ctrl` and left clicking the field allows you to round the value in the field. Pressing `-` when hovering cursor on the value allows you to negate it. Finally, you can evaluate math expressions while typing, see [this page](https://github.com/mchorse/aperture/wiki/Math-Expressions#operators) for all of the available functions and operations.

# Miscellaneous

Random features that don't specifically can be placed in a single category but useful to know about!

* [Color coding audio files](https://youtu.be/rBJKvb50zGA?t=337) — BBS mod has a panel, where you can pick an audio file located in `config/bbs/assets/audio/` folder, where you can color code the audio file with different colors. These color codes can be helpful to differentiate between different parts of the dialogue, if your audio track is to cluttered.
* [Making PBR textures for use with Iris/Oculus mod](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=124s) — this clip shows how to quickly setup a `_s.png` texture that would let you to define materials (like make parts of the texture shine) for a texture.
* [Motion blur without shaders via ffmpeg](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=329s) — this clip shows how you can configure BBS mod to add higher quality motion blur at the expense of render time. It also works without shaders!
* [Entity selectors](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=703s) — this clip shows a feature in BBS mod (that was also present in Metamorph) which allows you to target specific mobs to replace their appearance with a form.
* [Media conversion](https://www.youtube.com/watch?v=LWD-S5ckFeU) — BBS mod has a pretty neat feature where you can grab certain files types, and BBS mod will do some processing to turn that data into something more suitable to work with. This clip shows how BBS mod can convert different media formats. At the moment of writing this document, BBS mod `1.1` supports:
    * GIF to PNG sequence.
    * `.mp3`/`.mp4`/`.flac`/`.aiff` to `.wav`.
    * Any `.wav` to 16bit mono `.wav`.
    * Old `64x32` skins to new `64x64` skins as `.png`.
    * `.jpg` or `.jpeg` to `.png`.
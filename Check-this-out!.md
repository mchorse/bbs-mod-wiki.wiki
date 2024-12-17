This page contains a HUGE documentation regarding to BBS mod. Hidden features, stuff you should know, time codes to videos, etc. This is basically like a goldmine of information about BBS mod. I hope that you'll find it very useful!

# Forms

* [Anchor form demonstration](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=11s) — this form doesn't really do anything, besides being a placeholder for other forms to attach to. Due to the nature of forms and body parts, you can use it for your benefit to place a form that has weird pivot point and rotation into an anchor form, adjust the location of the form in the local space of the anchor form, and then you'll get a form that has way more comfortable conditions to work with!

# Models

* [Importing Blockbench models](https://www.youtube.com/watch?v=WcLZ5LKG0wE) — this tutorial is fully dedicated on how to import models into BBS mod. It's a part of the main tutorial series called BBS academy. Here is a breakdown of the time codes:
    * [Importing a static model with one texture and no animations](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=38s).
    * [Importing an animated model with one texture](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=136s).
    * [Setting up the head rotations for animated models](https://youtu.be/WcLZ5LKG0wE?t=230) — unfortunately, this process isn't automatic, so this section shows how to use `query.head_yaw` and `query.head_pitch` variables to make the character's head move. 
    * [Importing Chameleon mod models](https://www.youtube.com/watch?v=WcLZ5LKG0wE&t=281s) — you can get Chameleon models on [McHorse's Pub Discord server](https://discord.gg/qfxrqUF) in **#ch-models** channel.
    * [Importing `.vox` (MagicaVoxel) models] — BBS mod also supports `.vox` models, but don't go too crazy with the amount of voxels. BBS mod doesn't have an optimization to render these fast, and due to the way Minecraft rendering works in newer versions, they don't support caching geometry on GPU, making OBJ and MagicaVoxel model rendering slow.
* [Converting `.geo.json` models into `.bbs.json`](https://youtu.be/dUkak8Tp2o8?t=504) — just for convenience to have models as a single file, you can convert a `.geo.json` model into `.bbs.json` format.

# Miscellaneous

* [Making PBR textures for use with Iris/Oculus mod](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=124s) — this clip shows how to quickly setup a `_s.png` texture that would let you to define materials (like make parts of the texture shine) for a texture.
* [Motion blur without shaders via ffmpeg](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=329s) — this clip shows how you can configure BBS mod to add higher quality motion blur at the expense of render time. It also works without shaders!
* [Entity selectors](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=703s) — this clip shows a feature in BBS mod (that was also present in Metamorph) which allows you to target specific mobs to replace their appearance with a form.
* [Media conversion](https://www.youtube.com/watch?v=LWD-S5ckFeU) — BBS mod has a pretty neat feature where you can grab certain files types, and BBS mod will do some processing to turn that data into something more suitable to work with. This clip shows how BBS mod can convert different media formats. At the moment of writing this document, BBS mod `1.1` supports:
    * GIF to PNG sequence.
    * `.mp3`/`.mp4`/`.flac`/`.aiff` to `.wav`.
    * Any `.wav` to 16bit mono `.wav`.
    * Old `64x32` skins to new `64x64` skins as `.png`.
    * `.jpg` or `.jpeg` to `.png`.
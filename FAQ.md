## How do I install BBS mod on Forge?

Check out this [mini-guide on how to install](https://github.com/mchorse/bbs-mod-wiki/wiki/Check-this-out!#forge) BBS mod on Forge.

## Does BBS mod needs other mods?

On Fabric, you just need [Fabric API](https://modrinth.com/mod/fabric-api/) mod. On Forge, you need all of the 3 Sinytra Connector mods (see installation above).

## How do I make certain parts of texture glow?

Without shaders? It's not possible, but with shaders, you can make certain part of a texture glow by creating a specular texture. For more details, watch [this excerpt](https://www.youtube.com/watch?v=dUkak8Tp2o8&t=124s).

## There is some issue with preview, how can I fix it?

It must be mod incompatibility issue (you have a mod that breaks that feature). I suggest looking at the known [list of incompatible mods](https://github.com/mchorse/bbs-mod-wiki/wiki/#incompatible-mods) first, and, if it doesn't help, then try 50/50 approach:

Move half of the mods out of the `mods/` folder. If it still causes an issue, remove another half, and repeat. If the issue was fixed, move back half of the mods that you moved out, and repeat until you find the mod causing the issue.

## I don't have `pose` keyframe track, then how can I animate mobs?

`pose` keyframe track is only available for `bbs:model` forms, and not for `bbs:mob` forms. If you'd like to animate vanilla mobs, you can install [this model pack](https://discord.com/channels/1226883172856369243/1283681459558682786/1283681459558682786) by @pixe_gum ([invite link to Discord server](https://discord.gg/NpNvNtyrrH
)).

## There are invisible faces on my model (I can't see faces from both sides), how to fix it?

You need to disable culling for the model. Create a new file called `config.json`, and fill it with following text:
```json
{
    "culling": false
}
```
Save it, and it should instantly show the back sides. If you already have a `config.json`, then change `"culling": true` to `"culling": false` or add `,"culling": false` before last `}` in the file.

## After `1.2.7`, my `.obj` models no longer load... what can I do to fix them?

Due to `.mtl` baking feature in that update, all you need to do is to remove `.mtl` file and the model will work again!

## I really liked 3D Emoticons variants, but they are not present in BBS mod... how can I get them?

Download [this `.zip` file](https://cdn.discordapp.com/attachments/1227256255308107807/1378746183119405248/emoticons.zip?ex=68e5d031&is=68e47eb1&hm=1ef6b0aca67251ebbd45562946afb6b0f7a824a0474f895a834ffe8d6f6a772d&), and place all folders within it into `.minecraft/config/bbs/assets/models/emoticons/`, and you'll get them to work!

## How do I setup `ffmpeg`?

For video recording, media conversion (via file drag-and-dropping) and downloading by URL, you need `ffmpeg` to be installed. `ffmpeg` is a program that makes it so much easier to handle different media formats.

Video tutorial: https://www.youtube.com/watch?v=10EEpDaDD2Q&t=489s

### Step-by-step written tutorial

1. Download `ffmpeg` binaries: https://ffmpeg.org/download.html (for Windows direct link: https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z).
2. Unzip, via WinRaR or 7z, it someplace on your computer. **Recommended place**: the root of **disk C**, i.e. `C:\`.
3. Enter the `ffmpeg` folder you just extracted in Windows Explorer, and go to folder `bin`.
4. Click on the address bar, and copy the path. It should be something like: `C:\ffmpeg-7.1-essentials\bin`.
5. In BBS mod, click on the bottom left icon that says settings, and scroll down until you see Video capturing.
6. In the field that has `ffmpeg`, paste the path, and add `\ffmpeg.exe` (mind the `\` in front). In result, it should be something like `C:\ffmpeg-7.1-essentials\bin\ffmpeg.exe`.

This is it! Congratulations! `ffmpeg` is configured! 

### `ffmpeg` on Android

You can watch this tutorial regarding setting up `ffmpeg` on Android with something like PojavLauncher made by @mrgau_ntn: https://www.youtube.com/watch?v=QLB9jOeYAag
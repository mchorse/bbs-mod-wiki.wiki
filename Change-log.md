This page documents changes between BBS mod versions.

## `1.0-ea1`

This is the first build of Early Access. This release is basically port of my **BBS Studio** app as a Fabric mod for Minecraft `1.20.4`, but with a couple of extra features.

You can download it on [Patreon](patreon.com/McHorse) (this is a **mockup page** there is nothing there yet!). The builds are available for **BBS Early Access** ($5) tier and up!

### Keybinds

BBS mod's keybinds can be found in Options > Controls > Key Binds...

* Dashboard (`0` key by default) — opens main dashboard UI.
* Model Block Editor (`Home` key by default) — opens model block item editor, which allows to configure item's transformations. Can be opened only when the player holds a Model block in the main hand.

### Model blocks

Model block is a special block that can be used to hold decorations in your arms, or place decorations in the world.

* Added Model block (`bbs:model`) and Model block entity (`bbs:model_block_entity`), which possess following options:
    * Form — how model block will appear.
    * Shadow — toggles vanilla shadow underneath the model block.
    * Transform — allows you to translate, scale, and rotate the form.
    * Transform (3rd-person) — allows you to transform the item in the 3rd-person (**only available** in the Model Block Editor).
    * Transform (1rd-person) — allows you to transform the item in the 1st-person (**only available** in the Model Block Editor).
    * Transform (inventory) — allows you to transform the item in the inventory (**only available** in the Model Block Editor).
* Added Model Block Editor, which can be opened by pressing `Home` key (by default).
* Added Model Block panel, where model blocks can be edited in the world.
    `Ctrl + G` keybinds allows you to move the model block to the block at which the mouse cursor is pointed at.

### Film editor

Film editor is where all of the movie magic is happening. This panel offers many tools to create Minecraft macinimas: camera editor, replay editor, and voice line editor (TTS is powered by ElevenLabs).

* Added flight mode (can be toggled by pressing `F` key by default). When a clip is selected, some clips supports editing current position or rotation interactively, when in the flight mode.f
* Added clip-based camera editor. It features a ton of different clips to assist in camera work creation:
    * Added camera clips:
        * **Idle** clip — overwrites current camera position and rotation.
        * **Dolly** clip — moves the camera forward or backward, given distance.
        * **Circular** clip — revolves the camera around given point.
        * **Path** clip — traverses the camera through given point.
        * **Keyframe** clip — applies keyframes upon camera.
        * **Translate** clip — moves the camera relatively or absolutely.
        * **Angle** clip — rotates the camera relatively or absolutely.
        * **Drag** clip — smoothens the camera movement using accumulative (fast, but frame rate dependent and can be *unstable*) or deterministic (slow, but stable) models.
        * **Shake** clip — shakes the camera using sine and cosine.
        * **Math** clip — applies math expression to camera component(s).
        * **Look** clip — rotates camera toward entity(-ies), block or forward.
        * **Orbit** clip — attaches camera to an entity, with possibility to follow entity's rotation
        * **Remapper** clip — remaps the way time applies upon camera clips below.
        * **Audio** clip — plays audio track.
        * **Subtitle** clip — displays subtitle overlays using Minecraft's font renderer.
    * Added clip conversion mechanism, which allows to convert clip's type. Not all of the data is preserved, this feature is for convenience. Only certain clips support clip conversion: 
        * **Idle** to **Dolly**, **Path** and **Keyframe**.
        * **Dolly** to **Idle**, **Path**, **Keyframe**, and **Dolly**.
        * **Circular** to **Idle**.
        * **Path** to **Idle**.
        * **Keyframe** to **Idle** and **Keyframe**
    * Added ability to convert player recordings' path to **Keyframe** clip.
    * Added multi-selection by `Shift + LMB` dragging.
    * Added moving around selected clips by `Ctrl + LMB` dragging.
* Added replay editor. It allows you to record and animate actors:
    * Added entity keyframes editor, which allows you to manage general keyframes like position, rotation, extra model variables, etc.
    * Added form properties editor, which allows you to manage form property keyframes, which allow you to animate poses, color of the model, and other form properties.
    * Added context menu when right clicking in the preview, which allows you to:
        * Place a new replay at pointed position at cursor.
        * Insert X, Y and Z keyframes at pointed position at cursor.
    * Added form highlighter, which allows you to hover and right click on the current replay's forms to pick keyframes/bones for pose property. Picking the property in the list will jump the cursor to the nearest keyframe in the timeline. Holding `Shift` while right clicking will insert a keyframe at current tick for selected property.
    * Added controller, which can be toggled by pressing `H` key by default. It allows you to control current replay as it was an actor, using vanilla key binds (like WASD, moving mouse around etc.). You can switch between controlling modes by pressing `1`-`6` keys. `1` is for controlling character with WASD, and `2` and up are for controlling specific variables by moving the mouse.
    * Added replay recorder, which allows you to record actions or extra model variable. Pick the group you want to record (numeral key binds can be used to pick the group) and record the action.

### Morphing

Morphing is an ability of players turn into specific **forms**.

* Added dashboard **Morphing** panel, where you can pick the form you want to appear like in the world. Editing the form will show how form looks in the world.

### Forms

**Forms** (also known as **morphs** in Metamorph mod) determine how model blocks, actors and player will look like. It sets the appearance.

* Added form system, which allows you to specify an apperance in BBS mod's features. All forms have following features:
    * Body parts — allows you to put forms into forms, like the nested Russian doll.
    * Display name — allows you to name a form, that name will be displayed instead of form's ID.
    * Visible — allows you to toggle visibility of the form. This option also affects visibility of nested forms.
    * Transform — allows you to apply a transformation on the entire form.
    * Anchor — allows you to specify to which actor it can be attached. It's used only in the **Film editor**.
* Added factory forms:
    * **Billboard** `bbs:billboard` form (also known as **Image** morph in Blockbuster mod) — allows you to pick an image that would be displayed as a quad 3D.
    * **Block** `bbs:block` form — allows you to use Minecraft's block states as a form. Certain blocks can't be displayed *for some reason*, like water, lava, end portal, etc.
    * **Extruded** `bbs:extruded` form — It's like **Billboard**, but 3D or extruded. Think of it as **Item** morph, but you can specify your texture.
    * **Label** `bbs:label` form — allows you to use Minecraft's font renderer as a form. It could be used for signs, computer screen's text, etc.
    * **Item** `bbs:item` form — allows you to use Minecraft's items as a form.
    * **Model** `bbs:model` form — allows you to import animated models from Blockbench using BBS Model Ex/importer plugin.
    * **Particle** `bbs:particle` form — allows you to use Snowstorm/Bedrock particle inspired system.

### UI elements



### Miscellaneous

Everything else.

* Added dashboard **Supporters** panel, which links to some resources, and mentions and thanks BBS mod's supporters.
* Added dashboard **Texture manager** panel, which allows you to check out which textures are loaded by BBS mod, edit, and export them.
* Added dashboard **Graping calculator** panel, which allows you to play around with math expression engine that comes with BBS mod, and used by **Math** modifier and **Particle** system.
* Added dashboard screen keybinds:
    * `F1` toggles visibility of the current panel.
    * `F6` opens utility panel, which has some useful utility functions:
        * Open important folders
        * Reload textures, language stirngs, models, sounds, or terrain.
        * Resize window.
        * Analyze, compile, and edit language strings.
    * `F9` opens currently available list of keybinds.
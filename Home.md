# MilkDrop 2 Visualisation

*foo_vis_milk2* is a [foobar2000](https://www.foobar2000.org/) component that ports Winamp's MilkDrop 2 music visualizer. It additionally migrates rendering from DirectX 9 to DirectX 11.

## What is MilkDrop?

**MilkDrop** is a music visualization "plug-in" for the Winamp music player. As you listen to music through Winamp, MilkDrop renders the soundwaves in a visual feedback loop, driven by 3D graphics, to create a rich visual journey through sound.

**MilkDrop 2** is a major upgrade to the original MilkDrop visualizer, opening up the power of modern graphics chips and programmable pixel shaders to the realm of music visualization. Pixel shaders allow dozens, even hundreds of complex instructions to be executed for every pixel on the screen, every frame. Other new features include JPG textures, gaussian blurring, a preset "mash-up" feature, and a preset "history". MilkDrop 2 is backwards-compatible with presets from MilkDrop 1.

## Why *foo_vis_milk*?

The **Milkdrop 2** dynamically-linked library (DLL) [called *vis_milk2.dll*] requires both installing Winamp and the legacy DirectX runtime. Porting the library to DirectX 11 allows the visualization to be used with the DirectX runtimes included with Windows since version 7 SP1 and take advantage of better hardware rendering on modern GPUs. DirectX 11.1 in *foo_vis_milk* is a collection of multimedia application programming interfaces (APIs) which includes Direct3D 11.1, DXGI 1.6, Direct2D 1.1, and DirectWrite 1.1. Further, *foo_vis_milk* runs on both 32- and 64-bit operating systems and on Intel and ARM instruction set architectures (ISAs) and, importantly, leverages foobar2000's rich feature set and extensibility.

### Useful *foo_vis_milk2* Links

- [*foo_vis_milk2* Download Page](https://www.foobar2000.org/components/view/foo_vis_milk2)
- [foobar2000 Download Page](https://www.foobar2000.org/download)
- [*foo_vis_milk2* Documentation Wiki](https://github.com/jecassis/foo_vis_milk2/wiki)
- [*foo_vis_milk2* Discussion Thread](https://hydrogenaud.io/index.php/topic,125418.0.html)
- [*foo_vis_milk2* Source Code](https://github.com/jecassis/foo_vis_milk2)
- [Official Milkdrop Homepage](https://www.geisswerks.com/milkdrop/)
- [MilkDrop Online Forums](https://forums.winamp.com/forum/visualizations/milkdrop?forumid=81)

## Section Listing

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Tweaking](#3-tweaking-for-best-image-quality)
4. [Usage](#4-usage)
   1. [Keyboard Commands](#4a-keyboard-commands)
   2. [Preferences Page](#4b-preferences-page)
   3. [Preset Authoring](#4c-preset-authoring)
   4. [Rating System](#4d-rating-system)
   5. [Custom Messages](#4e-custom-messages)
   6. [Sprites](#4f-sprites)
5. [Troubleshooting](#5-troubleshooting)
6. [Known Issues / Tips](#6-known-issues--tips)
7. [Settings List](#7-settings-list)
8. [Using Line-In](#8-using-line-in)
9. [Acknowledgements](#9-acknowledgements)
10. [Version History](#10-version-history)

## 1. Requirements

1. foobar2000 2.0 or later ([https://www.foobar2000.org/](https://www.foobar2000.org/)).
2. Windows 7 SP1 or later for [DirectX 11.1](https://learn.microsoft.com/en-us/windows/win32/directx). Uses DirectX 11.1 (Direct3D 11.1, DXGI 1.6, Direct2D 1.1, DirectWrite 1.1) for rendering.
3. Hardware-based 3D graphics acceleration (i.e., a video card with 3D support) supporting DirectX 9 with at least 8 MB of video memory.
4. MilkDrop presets.

## 2. Installation

*foo_vis_milk2* can be downloaded from the [foobar2000 component browser](https://www.foobar2000.org/components/view/foo_vis_milk2). To install it:

- Download [foobar2000](https://www.foobar2000.org/download) and install.
- Import `foo_vis_milk2.fbk2-component` into foobar2000 using the "_File > Preferences > Components > Install..._" menu item and restart foobar2000 when prompted.
- Download and extract presets into this component's directory of foobar2000. This should be `<foobar2000 install folder>\profile\milkdrop2\presets`.
- Textures can also be added to `<foobar2000 install folder>\profile\milkdrop2\textures` and referenced in their accompanying configuration file `<foobar2000 install folder>\profile\milkdrop2\milk2_img.ini`.
- Custom messages can be entered into `<foobar2000 install folder>\profile\milkdrop2\milk2_msg.ini`.

> See [here](https://wiki.hydrogenaud.io/index.php?title=Foobar2000:Preferences:Components) for more information on installing components.

Once *foo_vis_milk2* is installed, launch it. Use _View > Visualizations > MilkDrop_ to launch the visualizer. Alternatively, embed it in the layout by using _View > Layout > Enable layout editing mode_. Load some music files into the playlist and start playing some music.

Quick Tips:

- To go fullscreen, double-click on the visualizer itself.
- To configure MilkDrop's options find the MilkDrop preferences page under _File > Preferences > Visualisations > MilkDrop_ or right click the visualizer and select _Launch Preferences Page_.
- Rigth click the visualizer for more options in the context menu.

If you have trouble getting MilkDrop to run properly after installation, try installing recent WHQL drivers for your video card. See the [troubleshooting](#5-troubleshooting) section of the documentation for more information.

### Presets

The preset files define the visualizations via pixel shaders, equations and parameters.

*foo_vis_milk2* is not packaged with any presets. Some presets enjoyed by Ryan Geiss (the MilkDrop 2 author) can be downloaded from his [website](https://www.geisswerks.com/milkdrop/). In addition, the projectM repository archives several preset and texture collections:

- [Cream of the Crop Pack](https://github.com/projectM-visualizer/presets-cream-of-the-crop): A collection of about 10,000 presets compiled by Jason Fletcher.
- [Base Milkdrop Texture Pack](https://github.com/projectM-visualizer/presets-milkdrop-texture-pack): Recommended for use with _any_ preset pack!
- [Milkdrop 2 Presets](https://github.com/projectM-visualizer/presets-milkdrop-original): The original preset collection shipped with Milkdrop and Winamp.

## 3. Tweaking for Best Image Quality

### a) Fullscreen Display Mode

When you run MilkDrop fullscreen, it runs in ["immersive" fullscreen](https://walbourn.github.io/care-and-feeding-of-modern-swap-chains-3/) mode. Generally speaking though, the speed (frame rate) and smoothness of MilkDrop will drop as the resolution (number of pixels on the screen) increases. So, if it's running to slow in fullscreen mode, try using it in a smaller window.

### b) Canvas Stretch

This option lets you trade resolution (crispness) for speed. If MilkDrop runs too slow, in any mode (windowed/fullscreen), try cranking up the canvas stretch to, say, 1.5X or 2X. The image will not look as crisp, but MilkDrop will probably run much faster (assuming that the graphics chip was the bottleneck).

### c) Mesh Size

This is the main option that affects how much processor (CPU) MilkDrop uses. If you crank it up far beyond the default, expect to be CPU-bound (where your framerate drops because the CPU is the bottleneck). To get MilkDrop to speed up, drop the mesh size back down. The mesh size decides how many points on the screen the per-vertex equations will be executed for; the higher the mesh size, the more fidelity you will see in the motion.

### d) Maximum Frame Rate

Most LCD screens usually run at a fixed frequency only - usually 60 Hz - meaning that they update the screen 60 times per second. However, sometimes the video driver reports that it supports other refresh rates, such as 72, 75, 85, etc... It is strongly recommended that (for fullscreen mode and for Windows in general) you choose a display mode with a 60 Hz refresh rate, for the smoothest possible animation. For this component, you will also want to choose maximum framerates that divide evenly into 60 - such as 60, 30, 20, 15, 12, 10, 6, 5, and so on - so that the number of times the LCD shows each frame of animation remains constant, resulting in the smoothest possible animation.

### e) Color (Bit) Depth: 16 or 32?

The answer, nowadays, is a resounding "32". Video memory is plentiful these days; use 32 bit color, for both your Windows desktop (...so that MilkDrop's windowed mode can
run at 32 bits) and for MilkDrop's Fullscreen Display Mode setting (where "B8G8R8A8" denotes 32 bits). In fact Windows 10 or later runs 32-bit only.

Some ancient video cards don't have enough memory to run MilkDrop properly (or smoothly) in 32 bits, though; you might want to try 16-bit color if your card has less than 32 MB of video memory, if you are using a laptop, or if your video card is significantly old. In the MilkDrop config panel, 16-bit modes show up as "555" or "565".

Windows 32-bit, runs with Gamma set to 2.2. Consequently, the 16-bit color Brightness slider has been removed. [The goal is to make the image as bright as possible, without oversaturating it (washing it out, often to bright pink or white). This setting also varies for different cards, depending on how the card rounds color values, so we recommend seeing how bright you can set the slider (closer to '0') without oversaturating the image. Usually, a setting of '0' or '2' works the best.]

## 4. Usage

### 4.a. Keyboard Commands

The following keys can be used to control MilkDrop while it is running.

> Note 1: pressing F1 while MilkDrop is running will show an abbreviated version of this list.

> Note 2: Keyboard messages from foobar2000 only propagate to the component during fullscreen or when the visualization window is not embedded in the player's layout.

```
GENERAL
  ESC: toggle interactive mode or exit fullscreen
  ALT + K: launch preferences page

PRESET LOADING
  BACKSPACE: return to previous preset
  SPACE: transition to next preset
  H: instant hard cut (to next preset)
  R: toggle random (vs. sequential) preset traversal
  L: load a specific preset (invokes the 'Load' menu)
  + / -: rate current preset (better / worse)
  scroll lock: lock/unlock current preset
      (keyboard light on means preset is locked which
       prevents random switch to new preset)
  A: aggregate preset - loads a random preset,
     steals the warp shader from a different random preset,
     and steals the composite shader from a third random preset.
  D: cycle between various lock-states for the warp and
     composite shaders. When one of these shaders is locked,
     loading a new preset will load everything *except* the
     locked shaders, creating a mix between the two presets.

PRESET EDITING AND SAVING
  M: show/hide the preset-editing menu
  S: save new preset (asks for the new filename)
  N: show per-frame variable monitor (see milkdrop_preset_authoring.html)

MUSIC PLAYBACK
  Z / X / C / V / B: navigate playlist (prev / play / pause / stop / next)
  u / U: toggle shuffle mode forward / back
  P: show playlist
  up / down arrow: volume up / down
  left / right arrow: rewind / forward 5 seconds
  SHIFT + left / right arrow: rewind / forward 30 seconds

STATUS INFORMATION
  F1: show help screen
  F2: show song title
  F3: show song length
  F4: show preset name
  F5: show frames per second (FPS)
  F6: show rating of current preset
  Y, F7: re-read custom message file (milk_msg.ini) from disk
  F8: jump to new presets directory
  F9: show shader help (in shader edit mode)

MENU / PLAYLIST / PRESETS
  ESC: exit menu
  BACKSPACE / left arrow: return to previous menu or exit menu if top
  ENTER / SPACE / right arrow: select or go to sub-menu
  up / down arrow: change selection up / down

SPRITES AND CUSTOM MESSAGES
  T: launch song title animation
  Y: enter custom message mode
      ##: load message ## (where ## is a 2-digit numeric code [00-99]
                           of a message defined in milk_msg.ini)
      *: clear any digits entered
      DELETE: clear message (if visible)
      F7: re-read milk_msg.ini from disk
  K: enter sprite mode
      ##: load sprite ## (where ## is a 2-digit numeric code [00-99]
                          of a sprite defined in milk_img.ini)
      *: clear any digits entered
      DELETE: clear newest sprite
      SHIFT + DELETE: clear oldest sprite
      CTRL + SHIFT + DELETE: clear all sprites
      F7: no effect (milk_img.ini is never cached)
  SHIFT + K: enter sprite kill mode
      ##: clear all sprites with code ##
      *: clear any digits entered
  CTRL + T: kill song title
  CTRL + Y: kill custom messages
  CTRL + K: kill all sprites
```

The following keys are for changing certain common parameters on the current preset.

```
MOTION
  i / I: zoom in / out
  [ / ]: push motion (`dx`) left / right
  { / }: push motion (`dy`) up / down
  < / >: rotate (`rot`) left / right
  o / O: shrink / grow the amplitude of the warp effect

WAVEFORM
  w / W: cycle through waveforms forward / back
  j / J: scale waveform down / up
  e / E: make the waveform more transparent / solid

BRIGHTNESS
  g / G: decrease / increase gamma (brightness) **

VIDEO ECHO EFFECT
  q / Q: scale second graphics layer down / up **
  F: flip second graphics layer (cycles through 4 fixed orientations) **

SHADERS
  !: randomize warp shader
  @: randomize composite shader

** These keys only have an effect on MilkDrop 1-era presets.
   In MilkDrop 2-era presets, these values are embedded in
   the shader, so you need to go into the composite shader
   and modify the code.
```

Note that there are more keys available, but because many are only relevant to people designing their own presets, they are listed in the [preset authoring guide](milkdrop_preset_authoring.html) instead.

### 4.b. Preferences Page

The preferences page lets you customize the way MilkDrop runs. To learn how to get to the configuration panel, see the [Installation](#2-installation) section above.

Once in the preferences page, tooltips guide you on the purpose of each setting. Just hover the mouse over the setting to see it.

### 4.c. Preset Authoring

See the [MilkDrop Preset Authoring](milkdrop_preset_authoring.html) document for instructions on how to create and save your own presets.

### 4.d. Rating System

The built-in rating system allows you to rate each preset on a scale from 0 to 5. A rating of 5 is very good, while a rating of 0 is the worst. The ratings decide how often the presets will be randomly loaded. If a preset has a rating of 0, it will never be randomly loaded (unless they're all zero; then they all have an equal chance).

To show the rating for a preset, press `F6`. You can adjust the rating for a preset with the `+`/`-` keys. When you make adjustments, they save automatically; there's no need to save the preset to make the rating change permanent.

Here's a recommended interpretation of the numeric values:

0 = never again  
1 = very ugly  
2 = mediocre  
3 = fair  
4 = good  
5 = downright stimulating

If a preset seems "lost" because its rating is 0 and it won't ever come back, you can always load it up by hitting `L` to bring up the 'Load Preset' menu. Then find the preset you want, load it (with `ENTER`) and hitting `+` to update its rating.

### 4.e. Custom Messages

#### ABOUT CUSTOM MESSAGES

The "Custom Message" feature of MilkDrop allows you to display short text messages on the screen while MilkDrop is running. They are highly configurable; you can set all of the following parameters: the font, the size, the positioning, color, bold state, italic state, and so on; and you can even have it randomize some of these properties.

#### CREATING THE MESSAGES

You can save up to 100 messages in the file `milk2_msg.ini` under the `profile\milkdrop2\` directory inside the foobar2000 installation location. To open this file, go to the Milkdrop Preferences Page screen (`CTRL + P`) and click the _Edit Custom Messages_ button. Or, you can just edit it
manually; it's plain text.

The first thing you see when you open the file is a bunch of lines that start with two forward slashes (`//`). These are comment lines, and they explain the syntax for adding a font or a message to the file. This is your main reference for finding out what all the parameters do for the fonts and messages; it is recommended that you leave this information in the file, although it can be removed or (modified) and the messages will
still work.

After the comments come first the fonts, then the messages. The fonts are simply a way to specify a typeface, bold state, italics state, and red/green/blue color for the font. You can configure up to 16 fonts like this (numbered 00-15). These fonts will serve as template fonts for the custom messages.

The next section is the actual messages. Each one has a text message (the `text` parameter) that will be shown to the user, and each one references one of the 16 fonts that were defined in the previous section. You can also specify the size (`size`), position (`x`, `y`), a growth factor (`growth`) that will grow/shrink the message over its lifetime, the number of seconds to show the message (`time`), and the fraction of that
time that is spent fading in (`fade`).

You can also randomize some of these values: `randx` and `randy` will randomly perturb the (x,y) coordinates every time the message is shown to the user, and `randr`, `randg` and `randb` will randomly perturb the (r,g,b) colors in the same way.

Finally, you can override any of the default properties for the font that this message uses: `face`, `bold`, `ital`, `r`, `g`, `b`.

#### INVOCATION AND USAGE

There are two ways to invoke custom messages: one automatic, the other manual.

The automatic way is to go to the Milkdrop Preferences Page screen (`CTRL + P`) and set the value in the _Time between random custom messages_ box to something greater than zero. This will cause MilkDrop to randomly display custom messages while it is running, and the average time (in seconds)
between messages will be the value entered here. If you wish to disable random custom messages, set this value to -1.0 (or any negative number). Note that all messages in the file have an equal change of being picked.

The manual way is to type in the two-digit code (00-99) of the message while MilkDrop is running. If you make a mistake while entering the first digit, just press the `*` key to start over.

> Note: you can't use the numeric keypad for message selection. Use the number row near the top of the keyboard.

Note that if you change the `milk2_msg.ini` file while MilkDrop is running, you will not be able to see the changes until you hit `F7`, which tells MilkDrop to re-read the file from disk.

### 4.f. Sprites

#### ABOUT SPRITES

The "Sprite" feature of MilkDrop allows you to display any image of your choice in the foreground (on top of MilkDrop) while it runs. The sprites can fade in and out, move around, respond to the music, and so on. You define them in the file `milk2_img.ini` under the `profile\milkdrop2\` directory inside the foobar2000 installation location—much like you define custom messages—each having an identifying code number from 00 through 99 (used
to invoke them). However, the way the individual sprites are defined is different; _you write code for them_, instead of just setting parameter values. This is a little bit tougher to do (it's very much like preset authoring), but adds a great deal of flexibility to what you can do with the sprites.

For album art, define a `img100` entry. Here is an example for a spinning animation:

```ini
[img100]
init_1=blendmode = 3;
code_1=rot = -time * 0.2;
code_2=new_scale = 0.7 + 0.2 * sin(time * 0.6);
code_3=sx = new_scale;
code_4=sy = new_scale;
code_5=new_alpha = .4 * min(0.9, max(0.2, 2 * max(treb - .05, treb_att) -1.1));
code_6=a = a * 0.03 + 0.10 * new_alpha;
```

#### CREATING THE SPRITES

You can define up to 100 sprites in `milk2_img.ini`. To open this file, go to the Milkdrop Preferences Page screen (`CTRL+P`) and click the _Edit Sprites_ button. Or, you can just edit it manually; it's plain text.

The first thing you see when you open the file is a bunch of lines that start with two forward slashes (`//`). These are comment lines, and they explain the syntax for creating a sprite. This is your main reference for finding out what all the parameters do for the fonts and messages; it is recommended that you leave this information in the file, although it can be removed
(or modified) and the sprites will still work.

After the comments come the sprite definitions. Each sprite is made up of one parameter that indicates the image file to use (this is the 'img=...' line), and two types of code: initialization code, and regular code.

The first—initialization code—is executed only once, when you launch the sprite. Use it to do one-time initialization of variables such as the opacity (`a`), rotation angle (`rot`), position (`x`, `y`), and so on. Or to invent new variables that you will access later. This code is marked by the `init_1=...`, `init_2=...`, etc... lines.

The second type of code—marked by `code_1=...`, `code_2=...`, etc...—is executed every frame, just prior to plastering the sprite on the screen. Use it to animate the sprite, moving it around (changing `x`, `y`), scaling it up and down (`sx`, `sy`), fading it in and out (`a`), changing its color, and so on.

See the comments included in the `milk2_img.ini` for full details and examples on how to author sprites.

#### INVOCATION AND USAGE

There is currently only one way to invoke sprites: manually. To do this, first press `K` to enter "sprite mode" (while running MilkDrop). Now, whenever you type in a two-digit code (00-99), MilkDrop will try to find and launch the sprite you've requested, from the `milk2_img.ini` file. If there is an error, it will display an error message in the upper-right corner. Note that to enter the two-digit code.

> Note: you can't use the numeric keypad for message selection. Use the number row near the top of the keyboard.

If you make an error entering the first digit of the code, just press `*` to start over. If you want to clear the most recently-invoked sprite, press `DELETE`. If you want to clear the oldest sprite, press `SHIFT + DELETE`. If you want to clear all sprites, press `SHIFT + CTRL + DELETE`.

If you want to clear sprites by their 2-digit code, press `SHIFT + K` to enter "sprite kill mode." Now, when you enter a two-digit code, instead of invoking the sprite, MilkDrop clears all running sprites with that two-digit code.

## 5. TROUBLESHOOTING

If MilkDrop has a critical problem (e.g. fails to load, freezes, etc.) or if the image is distorted, torn, corrupted, or all one solid color,
try the following two suggestions to resolve the problem. In 90% of these cases it can be fixed. If you have a different problem, scroll down past this part and try to find the appropriate symptom and its solution.

1.  UPDATE YOUR VIDEO DRIVER, OR TRY OTHER DRIVERS  
Almost all display problems are caused by buggy video drivers!  
A "driver" is a piece of software that translates graphics-related commands from programs, like MilkDrop, into the native language of your specific graphics hardware.  
In general, it's a very good idea to use only Microsoft-certified WHQL drivers for your video card.

2.  \[RE\]INSTALL THE COMPONENT  
If you're having a non-critical problem, browse the following list of common problems and their causes and solutions. Note that for each symptom-cause-solution block, there can be multiple symptoms with the same cause and solution, and the same symptom might be listed in multiple blocks.  
If the solutions below don't work for you, please visit the forums at [Hydrogen Audio](https://hydrogenaud.io/index.php/topic,125418.0.html), where you can read the most recent troubleshooting issues and solutions.

### ENTRY 1

#### SYMPTOM:

- Any error message saying "Failed to create ..." or "not enough memory...", or only a portion of the screen displays correctly; the rest is either filled with garbage or badly flickering

#### CAUSE:

1. Your video card might not have enough memory to run MilkDrop at the resolution (screen width and height) you've picked,
2. Your drivers might be out of date,
3. you might need to reinstall DirectX (very very rare), or
4. your graphics card might be to crappy to _actually_ run pixel shaders well.

#### SOLUTION:

1. To battle video memory problems:  
Go to the config panel and try smaller video modes (e.g., 320x240 is smaller than 640x480). Even better is to try a lower color bit depth; if you'd selected a 32-bit ("8888") video mode before, try a 16- ("565" or "555") or 24-bit ("888") one, for example. Note that it might only work in one of them; so make sure you try them all. Trying these things is especially important on laptops with limited video memory, or older video cards with a small amount of video memory.  
Finally, you can try locking the texture size (or "canvas size") to 256x256 pixels, just to see if that fixes the problem. If it does, try using a smaller fullscreen video mode to free up some memory, or if running windowed, close other graphics-hungry applications.

2. See below.

3. For instructions on how to reinstall DirectX or update drivers, [go here](#5-troubleshooting).

4. Go to the MilkDrop config panel (hit ALT + K) and on the second tab, in the "Pixel Shaders" box, select "None." Now does MilkDrop run ok? If so, your video card probably just can't reliably run pixel shaders, due to either inferior hardware, or it could be the driver. You can always try setting "Pixel Shaders" back to "Auto" and then installing a newer (preferably WHQL) video driver.

### ENTRY 2

#### SYMPTOM:

- When I go to the Load Preset menu ('L') in MilkDrop, some of the presets on disk are missing.
- I downloaded some new presets and put them in my Plugins\\MilkDrop2\\Presets directory, but I can't access them from within MilkDrop.

#### CAUSE:

You probably have an older video card that can't handle the pixel shaders needed to run some of the presets. MilkDrop automatically hides any presets from you that you can't run.

#### SOLUTION:

- You could buy a new graphics card - one that meets the minimum recommendation for MilkDrop 2. These cost less than $40.
- You could try forcing MilkDrop to try to run these presets. Sometimes MilkDrop just hides them from you because it predicts they will run horribly slow on your graphics card; in case it is wrong about that, try this. Go into the MilkDrop config panel (ALT + K) and go to the Additional Settings tab. Under the "Pixel Shaders" option, change it from "Auto" to "Shader Model 2" or "Shader Model 3". Then try to run MilkDrop and see if the presets appear. If they do, you're in luck; if they don't, your GPU really doesn't support those shader models.

### ENTRY 3

#### SYMPTOM:

MilkDrop always looks the same - it's always showing the same preset, and it never changes to a new preset unless I tell it to.

#### CAUSE:

Scroll Lock is on.

#### SOLUTION:

The Scroll Lock key is how you tell MilkDrop to lock the current preset - i.e., don't randomly transition to a new preset unless you do it. The state of the Scroll Lock key is remembered when you start or stop MilkDrop, too, so be careful of that. If you are experiencing this problem, you can fix it in any of the following three ways:

1. hit Scroll Lock while MilkDrop is running (and the viz window is active);
2. load up the MilkDrop config panel (ALT + K), go to the Additional Settings tab, and uncheck the "Start milkdrop with preset lock (scroll lock) key ON" box;
3. if you're using a modern skin, there is a "random" button on the frame of the window, which is the inverse of the Scroll Lock state - i.e. you probably have Scroll Lock on and "random" off. Click the "Random" button to turn random transitions back on (and notice that scroll lock gets turned off as a result).

### ENTRY 4

#### SYMPTOM:

I was browsing for presets from within MilkDrop ('L') key and got lost. How do I get back to my presets?

#### SOLUTION:

Two ways to fix this. The easiest is to just reset MilkDrop to its defaults - hit ALT + K to load the MilkDrop config panel, then click the 'Defaults' button. The next time you launch MilkDrop, it will start you in the default preset directory.

To fix it manually (and preserve all your settings), run MilkDrop, hit F8, and paste in this path: C:\\Program Files\\Winamp\\Plugins\\Milkdrop2\\presets \[or  equivalent\].

Another way to fix it is to hit 'L', and browse all the way down to the root folder (repeatedly select ".."), then go into Program Files, Winamp, Plugins, MilkDrop2, and finally, presets.

### ENTRY 5

#### SYMPTOM:

- things flicker through (such as my AIM window ticker, taskbar clock, web page animations, etc.) when I'm running MilkDrop in fullscreen mode.

#### CAUSE:

You're probably running MilkDrop fullscreen at the same resolution and color depth as your desktop, and Windows isn't properly handling MilkDrop's request for exclusive access to the screen, and is still letting other applications paint (draw) themselves.

#### SOLUTION:

Change either your Windows desktop resolution or color depth, or MilkDrop's fullscreen resolution or color depth, so that there is some difference between the two. (To change your Windows display settings, go to the Start Menu -> Settings -> Control Panel -> Display -> Settings tab, and then change the "colors" or "screen area" settings from there.) Also make sure you're not using "fake" fullscreen mode (...uncheck this box on the main screen of the config panel).

## 6. Known Issues / Tips:

1. Tip for video capture:  
   If you'd like to save sequences of video from this plugin, there are several programs out there that will let you do this. One such program is [OBS](https://obsproject.com/).

   > Warning: you will need a ton of free hard drive space, and a fast CPU helps.

2. Close other apps:  
   For the best graphics performance, try to close as many other applications as you can, before running the plugin, especially those that tend to work in the background, such as anti-virus or file-swapping software. Also, if you must leave other applications open, try to minimize them (i.e. shrink the window down to the taskbar) so that they stay out of the painting loop.

3. Windows / foobar2000 with per-user settings:
   Be aware that if you're running Windows as a non-admin user, you can't write to (or delete from) files in the Program Files directory. So, anything you try to write or save (like milkdrop's settings file, milk2.ini; or presets) will probably end up deep in some user-specific,
   virtualized "Program Files" directory somewhere on your hard drive.

Also, if you installed Winamp with per-user settings (instead of shared settings) - on any OS - be aware that your .INI files (milk2.ini, milk2_img.ini, milk2_cfg.ini) are all stored in a folder like this: `C:\\Documents and Settings\\\\Application Data\\Winamp\\Plugins`

(Note that 'Application Data' is a hidden folder.) However, presets, textures, and things like that are all shared between users, in the real `c:\\Program Files\\\winamp\\plugins\\milkdrop2` folder. If you want to keep your presets separate, you can still do that, though - just put them in a personal folder, and then seek to it from within MilkDrop. If you're using per-user settings in Winamp, it will remember which folder you last used.

## 7. Settings List

Here are the settings list, where they can be found and their default values (mostly from the `milk2.ini` defaults). You can return to the default values by pressing the "Reset page" button when in the "MilkDrop Preferences Page".

Settings controlled in the MilkDrop Preferences page:

```
bPresetLockOnAtStartup = false
    Check this box to make MilkDrop automatically start in 'preset lock' mode, meaning that the preset will not change until it is manually changed." //\n(either by pressing SPACE, hitting H for a hard cut, or by selecting a new preset from the 'L'oad menu).\n\nUse the SCROLL LOCK key while MilkDrop is running to toggle the preset\nlock on or off. When the SCROLL LOCK light is on, that means that the preset lock is also on, and vice versa.
bPreventScollLockHandling = true // overridden from false in milk2.ini
    Check this box to prevent MilkDrop from controlling the Scroll Lock key state.
bWarningsDisabled2 = false
    Check this box to disable all errors and warning messages that appear in the upper-right corner of the screen.
bEnableRating = true
    Check this box to turn off the preset rating system. Normally, when MilkDrop randomly selects presets, it weighs them based on their ratings. This setting will bypass the weighing so all presets to have an equal chance of being chosen.
max_fps_fs = 30
    This selection controls the maximum number of times the image will be updated, per second." //\nFramerate is also commonly called 'FPS', or 'frames per second.'\n\nIf the plug-in is running too quickly for your taste, you can lower the maximum framerate to slow it down. You might also want to do this if the plug-in is 'hogging the CPU' and slowing down other applications.\n\nTypically, a framerate of 30 looks good; 60 looks great. The human eye has a hard time processing more than 60 frames per second, though.\n\nNote that if the animation is rendering below the maximum framerate here, your CPU will likely be in 100%% use, leaving your computer somewhat unresponsive. If this is the case, try lowering the maximum. framerate until it takes effect, and then your computer should become more responsive.\n\nAlso keep in mind that it's a good idea to try and set the maximum framerate to the current refresh rate of your monitor (e.g., 60 Hz, 72 Hz, etc.) or an integer factor of that number; for example, at a 72 Hz monitor refresh rate, good maximum framerates would be 2, 3, 4, 6, 8, 9, 12, 18, 24, 36, or 72.
bShowPressF1ForHelp = true
    Uncheck this box to prevent the "Press F1 for Help" message from appearing when MilkDrop starts.
allow_page_tearing_fs = false
fTimeBetweenPresets = 16.0f
    The minimum amount of time that elapses between preset changes (excluding hard cuts, which take priority). The old preset will begin to blend or fade into a new preset after this amount of time, plus some random amount of time." //(as specified below in the 'additional random time' box). Add these two values together to get the maximum amount of time that will elapse between preset changes."
fTimeBetweenPresetsRand = 10.0f
    The additional random maximum number of seconds between preset fades (a.k.a., preset changes or soft cuts).
fBlendTimeAuto = 2.7f
    The duration, in seconds, of a soft cut (a normal fade from one preset to another) that is initiated because some amount of time has passed." //A value less than 1 will make for a very quick transition, while a value around 3 or 4 will allow you to see some interesting behavior during the blend.
fBlendTimeUser = 1.7f
    The duration, in seconds, of a soft cut (a normal fade from one preset to another) that is initiated when the 'H' key (for a hard cut) is pressed." //A value less than 1 will make for a very quick transition, while a value around 3 or 4 will allow you to see some interesting behavior during the blend.
fHardCutHalflife = 60.0f
    The amount of time, in seconds, between hard cuts. Hard cuts are set off by loud beats in the music, with (ideally) about this much time in between them.
fHardCutLoudnessThresh = 2.5f
    Use this loudness slider to adjust the sensitivity of the beat detection algorithm used to detect the beats that cause hard cuts." //A value close to 'min' will cause the algorithm to be very sensitive (so even small beats will trigger it); a value close to 'max' will cause only the largest beats to trigger it."
bHardCutsDisabled = true
    Check this box to disable hard cuts; a loud beat will never cause the preset to change.
n16BitGamma = 2
    Use this brightness slider to control the overall brightness of the image for 16-bit color modes." //If the image is continually washed out to bright purple or white, crank this down to (probably) zero. If the image is chronically dark, crank this up.\n\nNote that the slider is not visible when the nearby 'guess' checkbox is checked. Uncheck it to manually set the brightness.\n\nAlso note that this brightness adjustment is only a concern in 16-bit color modes; 32-bit doesn't have this problem. So, if you're running Windows in 16-bit color, this slider will affect\nwindowed, desktop, and 'fake' fullscreen modes. And if you've selected a 16-bit fullscreen display mode, it will affect that too.
bAutoGamma = true
    Check this box to ask MilkDrop to make an educated guess for the 'brightness control for 16-bit color' setting, based on the video card vendor." //This usually gets it, but not always.\n\nThe slider is only visible when this option is unchecked.\n\nSee the help for the slider for more information.
nMaxImages = 32
nMaxBytes = 16000000
    Use these selections to limit how much video RAM MilkDrop will try to use to cache textures. They only become relevant when there are a large number of textures in the 'milkdrop2\\textures' directory." //Say you set up some kind of art kiosk with thousands of large images, this\noption lets you tweak how much video RAM MilkDrop will try to use to\ncache textures. The only point of cacheing textures is so that \nwhen loading a new preset, if the preset needs to load textures,\nif they were already loaded once and are still cached in memory, \nthe load will be much smoother.\n\nGo ahead and crank this up; MilkDrop's core internal textures will\nalways take precedence over disk textures anyway, so it's pretty safe.
nMaxPSVersion = -1 // -1 = auto, 0 = disable shaders, 2 = ps_2_0, 3 = ps_3_0
    This setting is not relevant for DirectX 11 MilkDrop, pixel shaders are compiled with Shader Model 4.0 ('ps_4_0_level_9_1') at minimum." //MilkDrop 1 did not use programmable pixel shaders - instead, it used the fixed-function graphics pipeline. If your graphics chip is older and doesn't support pixel shaders, or doesn't support the ideal pixel shader version (2.0) for MilkDrop 2, then this should be auto-detected without a problem, and MilkDrop will simply skip over any presets that can't run on your graphics chip. (These presets will also be hidden from view, in the preset list.)\n\nIf you'd like to force MilkDrop to try and allow higher (or lower) versions of pixel shaders, use this option.\n\nFinally, if you want to prevent MilkDrop from running any pixel shader 3.0 presets (because it's too slow for them), you can just set this option to version 2.0, and MilkDrop will avoid those presets.
bSongTitleAnims = true
    Check this box to automatically launch song title animations whenever the track changes."
fSongTitleAnimDuration = 1.7f
    The duration, in seconds, of song title animations."
fTimeBetweenRandomSongTitles = -1.0f
    The mean (average) time, in seconds, between randomly-launched song title animations. Set to a negative value to disable random launching."
fTimeBetweenRandomCustomMsgs = -1.0f
    The mean (average) time, in seconds, between randomly-launched custom messages (from 'milk_msg.ini'). Set to a negative value to disable random launching."
nCanvasStretch = 0
    MilkDrop works with an internal texture, or canvas, to do all of its graphics rendering. The speed (framerate) that MilkDrop runs at is inversely proportional to the number of pixels that are in this canvas." //So, to render things internally at a smaller resolution, but stretch them up for display, you can use this option. It will\nmake the image look a bit softer and less crisp or detailed,\nbut - especially for older graphics hardware - things will run\nmuch faster.\n\nKeep in mind, a stretch factor of 2X, for example, means that there\nwill be half as manypixels to simulate on both the X and Y axes, \nso MilkDrop will actually run FOUR TIMES as fast. With a stretch\nfactor of 3X, it will run 9X as fast (hypothetically). And so on.
nGridX = 48 //32
nTexSizeX = -1 // -1 means "auto"
nTexBitsPerCh = 8
    This setting determines the precision of the colors displayed. It is not relevant for DirectX 11 MilkDrop, all textures use 32-bit color depth." //This setting determines the precision of the colors displayed. Higher bit depths are better. A bit depth of 8, for example,\nmeans that in the graphics hardware, the image can have 2^8, or 256,\npossible shades (each) of red, green, and blue.\n\nA bit depth of 8 looks decent, but 16 is much better.\nHOWEVER, only high-end video cards (as of 2007) usually support\nit properly.  Older cards can't do 'bilinear interpolation'\nwith 16-bit render targets, meaning that the image will get\nvery grainy and 'digital' looking, so PLEASE WATCH OUT FOR THIS.\n\n32 bits is excessive and slow, don't ever use it.\n\nNote that your monitor can only show 256 shades of each color;\nhowever, if the internal image (that is repeatedly warped and modified\nfrom frame to frame) has better color precision (~16 bits), then \nthe colors in the image will maintain their fidelity as they slowly\nerode and warp, over time.
szTitleFormat = "%title%"
    Set a song title format string using foobar2000 script."
szArtworkFormat = ""
    If nothing is set, then foobar2000 will use the album metadata. To override, set either a fully-qualified path or a foobar2000 script that returns the file path of the artwork to display."
bSkipCompShader = false
    Check this box to skip composite shader blending to minimize the strobing effect on the bottom and right edges of the screen."
stFontInfo = _stFonts.fontinfo
```

Settings controlled in the foobar2000 Advanced Preferences page:

```
bDebugOutput = false
szPresetDir
```

State settings saved on close and restored on launch. Several of these are controlled in either the context menu or via the keyboard shortcuts:
```
bShowFPS = false from F5
bShowRating = false from F6
bShowPresetInfo = false from F4
//bShowDebugInfo = false
bShowSongTitle = false from F2
bShowSongTime = false from F3
bShowSongLen = false from F3 twice
bShowShaderHelp = false F9 (in shader edit mode)
bPresetLockedByCode from ScrlLck
bEnableDownmix = false from right-click menu
bShowAlbum = false from right-click menu / empty art title above
```

Preferences derived from other settings or hidden altogether:
```
//bTexSizeWasAutoPow2 = false
//bTexSizeWasAutoExact = false
//nTexSizeY = -1 // -1 means "auto"
//nGridY = 36 //24
nBackBufferFormat = DXGI_FORMAT_B8G8R8A8_UNORM
nDepthBufferFormat = DXGI_FORMAT_D24_UNORM_S8_UINT
nBackBufferCount = 2
nMinFeatureLevel = D3D_FEATURE_LEVEL_9_1
bEnableHDR = false
szPluginsDirPath
szConfigIniFile progile/milkdrop2/milk2.ini
szMilkdrop2Path progile/milkdrop2
szMsgIniFile progile/milkdrop2/milk2_msg.ini
szImgIniFile progile/milkdrop2/milk2_img.ini

//nFpsLimit = -1
//bShowSongInfo
//bShowMenuToolTips
//bFixPinkBug = -1
//bAlways3D = false
fStereoSep = 1.0f
//bFixSlowText = true
//bAlwaysOnTop = false
//bWarningsDisabled = false
//bAnisotropicFiltering = true
bPresetLockedByCode = false
```

## 8. Using Line-In

If you want to use your sound card's Line-In or CD Audio inputs for sound data (instead of pre-recorded files), you need to leverage a different foobar2000's functionality to do so. One component with such capability is [_foo_record_](https://foobar.hyv.fi/?view=foo_record). Do the following:

1. CONNECT WIRES  
   Connect your audio source (a stereo, a live feed, whatever) into the line-in (or microphone) 1/8" jack on your sound card. You might want to test and verify that your cable is good before doing this.
2. SELECT SOUND INPUT CHANNEL & ADJUST VOLUME  
   In Windows, double-click the speaker icon in your systray (where the clock is). Then, on the menu, go to Options -> Properties and select the "Recording" option. Then make sure the Line In (or Microphone) input channel (whichever is appropriate for your case) is SELECTED (with a check mark) and that the volume is close to, or at, the maximum. Hit OK.
3. TELL FOOBAR2000 TO USE LINE-IN  
   Open foobar2000, and hit CTRL + L (the "Open Location" hotkey). Now type in "record://" as the location you want to open. (Leave out the quotes and make sure you use FORWARD slashes.) Hit PLAY ('x' key for the lazy), and the little built-in oscilloscope (or spectrum analyzer) in foobar2000 should start showing your signal.
4. RUN MILKDROP  
   Run MilkDrop as usual. If the waves are too small or large, either adjust the volume from Windows' Volume Control, or adjust the sound level at the source.

If you are doing shows using live audio, and if you have a multiple monitor setup, you might also want to use the "VJ mode" feature, which lets you control MilkDrop (even editing shaders on the fly, etc.) via a separate monitor.

## 9. Acknowledgements

A very special thanks and triple word scores out to Francis Gastellu and Justin Frankel for the use of their quite-excellent realtime mathematical expression evaluation library, evallib.

A huge thanks to Rovastar for running milkdrop.co.uk and all of the work and passion he has put into making MilkDrop great.

Also, a super special thanks go out to the following preset authors for their excellent artistic and mathematical work:

Aderrasi  
Bill Melgren  
Che  
CTho  
Idiot  
Illusion  
Krash  
Mstress  
Rovastar  
Rozzor  
Studiomusic  
Telek  
Tobias Wolf Boi  
Unchained  
Zylot

...and to everyone else who has contributed.

*foo_vis_milk2* is released under the Mozilla Public License (MPL) version 2.0. Component source code can be obtained from:

- https://github.com/jecassis/foo_vis_milk2 (Mozilla Public License 2.0, BSD 3-Clause License, MIT License)
- https://www.geisswerks.com/milkdrop/ (Nullsoft BSD License)
- https://www.foobar2000.org/SDK (foobar2000 SDK License, zlib License)
- https://wtl.sourceforge.io/ (Microsoft Public License)
- https://www.cockos.com/EEL2/ (zlib License)
- https://github.com/projectM-visualizer/projectm-eval (MIT License)
- https://github.com/microsoft/DirectXTK (MIT License)
- https://wtl.sourceforge.io/ (Microsoft Public License)
- https://learn.microsoft.com/en-us/cpp/atl/atl-com-desktop-components (Proprietary License)
- https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/ (Proprietary License)

## 10. Version History

**MILKDROP 2.1 (February 2009)**  
a Winamp visualization plug-in by Ryan Geiss  
copyright (c) 2001-2009 Nullsoft, Inc.

[return to top](#milkdrop-2-visualisation)
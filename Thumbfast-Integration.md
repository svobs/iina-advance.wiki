# Running IINA Advance with Thumbfast Integration

### Abstract

I hacked this together at the last minute for IINA Advance 1.3. It was meant to be a toy experiment, but somehow it came together surprisingly fast, so I decided to add some formal support for it in the release. The 1.4 release added improved support for encoding mode and expanded the drawing area to the entire window, which smoothed out some wrinkles. It is now possible to link to the IINA Advance binary for thumbnail generation, so a separate copy of mpv is no longer needed. Still, a few issues remain. See below.

Comments welcome, but use at your own risk.

### Description

(Just found a major issue after writing this: it currently doesn't work when playing videos in 2 different windows. Looks like they are interfering with each other You may actually see static noise.)

When everything is properly set up, and `Enable thumbfast integration` is checked, IINA Advance will stop generating its own thumbnails, and will instead rely on `thumbfast.lua` to generate them. It will then direct the script to display them with the same behavior & positioning as it would with its own thumbnails.

Thumbfast is shockingly fast given that it is spawning multiple processes in the background, and it works for a wider variety of formats than IINA's FFmpeg-based thumbnail generator, and appears to be more robust in the face of strange data or partially invalid files.

The thumbfast integration has some limitations, however. Notably:

1. Thumbnails are lacking shadow or any border decorations.
2. (Probably a slightly bigger problem...) it currently doesn't work with more than one player window open. Thumbnails for one window will be shown for the other, or may even show static (interleaved thumbnails..?). I still have not dug into the script to determine how to handle this differently, mostly because I am still not very proficient with Lua.
3. Each of the background processes launched by thumbfast seems to remain open until explicitly told to quit by thumbfast. So if IINA Advance (the foreground process) dies an abnormal death, these background processes will become zombies and may even cause IINA Advance to appear to hang or ignore future attempts to re-launch it via its Dock icon. Fortunately, this should almost never happen, but if it does, the safest way to put everything right is to open a terminal and execute `pkill IINA` to make sure all the zombies are dead.

I see value in learning from thumbfast so that at some point, a future release of IINA-A can emulate its behavior to render thumbnails as quickly and reliably, and then we'll be off to the races to implement some great features. Alas, it's one of many things on the to-do list.

### Setup steps 

1. Open IINA Advance and go to the `IINA Advance` menu > `Settings…`, then click on the `Advanced` tab.
   1. Make sure `Enable advanced settings` is checked.
   2. Check the box labelled `Enable thumbfast integration`. The little cryptic 🧪 (test tube) symbol warns you that this is experimental and by checking the box next to it you have consented to its terms of service.
   3. Make sure `Use config directory` is checked, and either use the default `~/.config/mpv/`, or click `Choose…` to change to a different one. But this directory must exist. Make a note of its location for the next step.
2. Go to the thumbfast Github page (https://github.com/po5/thumbfast) and download 2 files: `thumbfast.lua` and `thumbfast.conf`. Go to the config directory you specified in the previous step:
  a. Create a `scripts` folder inside the config directory if not already present. Move `thumbfast.lua` into it. (Do not change its name to thumbfast2.lua or anything like that - it will silently fail.)
  b. Create a `script-opts` folder inside the config directory if not already present. Move `thumbfast.conf` into it.
3. Edit `thumbfast.conf` in a text editor. You can change most of its settings later, but to get running we only care about the last item: `mpv_path=mpv`. *You need to change this to the absolute path of the IINA Advance app*. Assuming you have put it in the standard place, `/Applications`, the path should be:
   ```
   mpv_path=/Applications/IINA Advance.app/Contents/MacOS/IINA Advance
   ```
4. Open `IINA` > `Settings…` again, then click on the `UI` tab:
  a. Scroll to the `Title Bar and Controller` section and ensure `Enable Controller` is checked.
  b. Scroll to the `Thumbnail Preview` section and ensure `Enable thumbnail preview` is checked. You can also choose to enable in music mode and/or during seeks. Starting with v1.4, the options `Enable for remote files`, or with `Border`, `Scale`, and other style settings will be hidden because they are not relevant when using thumbfast. You will make changes to `thumbfast.conf` instead.
5. Restart IINA Advance to ensure that any changes made in previous steps take effect.
6. Finally, open a video window and move the mouse over the playback slider in the OSC. If within a few seconds you see a thumbnail, and you didn't see any error messages displayed in the window, you are up and running!
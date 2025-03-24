# Running IINA Advance with Thumbfast Integration

### Abstract

I hacked this together at the last minute for IINA Advance 1.3. It was meant to be a toy experiment, but somehow it came together surprisingly fast. Props to the thumbfast team for making it this easy!

It is not well-tested, however, nor have I even explored thumbfast's entire feature set. Feel free to report issues, but use at your own risk.

(Just found a major issue after writing this: it currently doesn't work when playing videos in 2 different windows. Looks like they are interfering with each other You may actually see static noise.)

### Description

When everything is properly set up, and `Enable thumbfast integration` is checked, IINA Advance will stop generating its own thumbnails, and will instead rely on `thumbfast.lua` to generate them. It will then direct the script to display them with the same behavior & positioning as it would with its own thumbnails.

Thumbfast is shockingly fast given that it is spawning multiple mpv processes in the background, and it works for a wider variety of formats than IINA's FFmpeg-based thumbnail generator, and appears to be more robust in the face of strange data or partially invalid files.

The thumbfast integration has some limitations, however. Notably:

- Thumbnails are lacking shadow or any border decorations.
- Due to the tight coupling between the script and the rendering engine, the thumbnails are confined to being displayed directly over the video itself. This means they can't make use of any black empty space in the window around the video.

Hopefully a future release of IINA-A can take a similar approach as thumbfast while retaining its existing feature set, so there will be no need to choose between the two.

### How to get up and running 

1. Install a copy of mpv for the script to use for thumbnails. (For some reason yet to be determined, IINA does not react well when the thumbfast script tries to spawn it.) In testing I used the HomeBrew build (`brew install mpv`), which installed mpv 0.39.0_2. But any version 0.38 or above is officially supported; you just need to know where it is installed.
2. Open IINA Advance and go to the `IINA` menu > `Settings…`, then click on the `Advanced` tab.
  a. Make sure `Enable advanced settings` is checked.
  b. Check the box labelled `Enable thumbfast integration`. The little cryptic 🧪 (test tube) symbol warns you that this is experimental and by checking the box next to it you have consented to its terms of service.
  c. Make sure `Use config directory` is checked, and either use the default `~/.config/mpv/`, or click `Choose…` to change to a different one. But this directory must exist. Make a note of its location for the next step.
3. Go to the thumbfast Github page (https://github.com/po5/thumbfast) and download 2 files: `thumbfast.lua` and `thumbfast.conf`. Go to the config directory you specified in the previous step:
  a. Create a `scripts` folder inside the config directory if not already present. Move `thumbfast.lua` into it.
  b. Create a `script-opts` folder inside the config directory if not already present. Move `thumbfast.conf` into it.
4. Edit `thumbfast.conf` in a text editor. You can change most of its settings later, but to get running we only care about the last item: `mpv_path=mpv`. *You need to change this to the absolute path of your copy of mpv*. Because I installed mpv using HomeBrew, this was easy. I opened Terminal.app and typed `which mpv` and copied the path it gave me. So the last line of my `thumbfast.conf` reads as:
```
mpv_path=/opt/homebrew/bin/mpv
```
5. (Fortunately, if you get `mpv_path` wrong, thumbfast will loudly complain when you launch IINA-A and try to play a video.) Now launch IINA Advance again (or quit & relaunch if you stil have it open, to ensure everything takes effect).
6. Open `IINA` > `Settings…` again, then click on the `UI` tab:
  a. Scroll to the `Title Bar and Controller` section and ensure `Enable Controller` is checked.
  b. Scroll to the `Thumbnail Preview` section and ensure `Enable thumbnail preview` is checked. You can also choose to enable in music mode and/or during seeks. Don't bother with `Enable for remote files`, or with `Border`, `Scale`, and other style settings because they will be ignored when using thumbfast. You will make changes to `thumbfast.conf` instead.
7. Finally, open a video window and move the mouse over the playback slider in the OSC. If within a few seconds you see a thumbnail, and you didn't see any error messages displayed in the window, you are up and running!
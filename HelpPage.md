MikuVideo is a simple tool for beginners in MikuMikuDance, it allows you to inspect videos by zooming and moving frame by frame, convert videos to quickly send them to social networks and convert videos to a format compatible with MikuMikuDance for background and screen.

# Inspect Video

![MikuVideo Video Gui ](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_video_avi.PNG)

Yes, we will improve the graphic chart in the next version ;o)

Load the video ( .avi .mp4 .webm .mkv any format known to ffmpeg ) using the AVI Video button, the video is played immediately.
Show the number of frames (@30Fps) and duration Minutes:Seconds.Hundredth of a second

* Start and Stop : You can indicate the starting frame in frame number @30fps, the same for the ending frame.
* By default start=0, stop = end of video
* For more complex editing, use video editing software.
* The second Sound/Wave button allows you to open a .wav sound file or another video.

## Basic button

![MikuVideo Video Gui Barre](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_barre.PNG)


* Large slider = cursor in the video => click + drag of the purple ball

* The bottom bar buttons, From left to right

    * Playback speed, default, 30Fps.
    * Click on the area => Return to 30Fps
    * Mouse wheel = speed variation from x0.125 / 3.8Fps to x2 / 60Fps (beyond this can cause the graphics card to overheat)

* Reading mode, one click on these buttons =>

    * <- reverse, reading towards the beginning (an ordeal for the program and the ears)
    * || pause
    * -> forward normal direction for a video

* Display of current position
    * Position in Minutes:Seconds.Hundredth of a second
    * (one frame = 0.033 seconds 1/30 second…)
    * Position in frame, it starts at 0, at a rate of 30Fps (Miku standard)
    * Mouse wheel => switch to frame by frame mode and increment or decrement of the position in frame, precise positioning.

* Slider for sound adjustment

* Speaker to mute and unmute the sound (yes it's stuck, next version...)

* Zoom part
    * Square button: reset (100%) zoom
    * [-] and [+]: more or less zoom
    * Mouse wheel on this area: zoom change

* Command in the visualization window (click once in the window to put the focus in it (this will be improved in the next version).
    * [F] key = Toggle between Full screen / windows

    * Mouse Wheel => switch in frame by frame mode, increment/decrement frame position
    * SHIFT + Mouse Wheel => Zoom + or -
    * Click + Drag = pan = moving the viewing area

    * if you don't have wheel ...
    * SHIFT + Click + Drag = zoom + / -
    * CTRL + Click + Drag = switch in frame by frame mode, increment/decrement frame position

    * also with the keyboard
    * [<-] [->] = Frame by frame movement
    * [^] [v] up/down = Move 30 frames, 1 second
    * SHIFT + arrow keys = Zoom
    * SPACE = toggle pause/play
    * CTRL + 'T'  for Take snapshot, image in png format stored in Snapshot directory same level than main video.


# Convert from MikuMikuDance to mp4.

![MikuVideo Gui convert ](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_convert.PNG)

Why is useful : You can send any format of video to YouTube, they have the best converter of the world.
But, big file is big time and big data consumption, if you use a mobile plan for the internet connection, it's going to cost you an arm and a leg.

    * 30 seconds 4K Avi/Raw = 4000 MB (4 GB Giga-byte)
    * 30 seconds 4K Avi/UtVideo = 400 MB
    * 30 seconds 4K mp4 = 40 MB

## Convert to mp4 with an Offset from frame 0 for sound

![MikuVideo Gui sound ](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_sound.PNG)


Why is useful : To restore the sound of a video. MikuMikuVideo has a bug, if you don't start in frame 0, it doesn't put sound on the output video.  
To remedy this => with the Sound/Wave button select the wav or mp4 file or even a video with the soundtrack in the right place (video starting in frame 0).

Indicate in offset the frame number where the main animation video begins.

When generating the mp4 video, the two elements will be assembled (video from the first and sound from the second) at the correct frame number.

To start MP4 conversion, select to MP4 and click on the button, at the end the mp4 video is visualized in MikuVideo and you can inspect it.

The name is that of the AVI video with the extension, which is changed to .mp4

# Convert to MikuMikuDance for background or screen

Why is useful : To use a video dropped from the sky for example by YtDL or Youtube Downloader (installed by MikuInstaller), you must convert the mp4, AV1, Mkd, (all) format to an old format compatible with MikuMikuDance.

This old codec is not efficient and we can clearly see the compression mosaic, so it is interesting to always take a high definition HD video 1024p or more before converting it to AVI.

    * Select the video using the [Video AVI] button (opens any format)
    * Defines the start and end by Start/Stop
    * Select Convert to AVI for Background/Screen and click [Convert]
    * Wait, the conversion is slow, at the end the video opens in MikuVideo

## Use the video in MikuMikuDance

![MikuVideo Help MMD menu ](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_mmd_background.PNG)

    * Load it into MikuMikuDance > Background > Load Background Video, select the converted AVI file.

### For screen display usage.

    * Disable "Show Background AVI File (A)"
    * Select "Screen capture ON - ON Mode 03 (B)"

### For background display usage ( for Motion Trace ).

    * Enable "Show Background AVI File (A)"
    * Select "Screen capture OFF (V)"
    * SHIFT + Drag on Zoom icon on top right => Zoom + / - the video
    * SHIFT + Drag on Move icon on top right => Pan the video
![MikuVideo Help MMD zoom pan ](https://github.com/LauraKami/MikuVideoDL/blob/main/wiki/gui_mmd_buttons.png)


## Convert to a .wav format for Sound Track

Same, except that the video is converted into a wav file @ 44100Hz (the format and frequency imposed by MikuMikuDance, otherwise there is a sound shift in the long run).

## Convert the sound track to mp3

Oups, not ready, for next version ;o)

Ditto, to listen to it on your mp3 player (phone ;o) to get the music in your head and repeat the choreography ;o)

## Have fun with MikuMikuDance & MikuVideo 
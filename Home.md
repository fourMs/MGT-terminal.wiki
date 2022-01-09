The Musical Gestures Toolbox for Terminal is made for doing various video-related tricks in the terminal. This is mainly based on the power of [FFmpeg](http://ffmpeg.org/) and [ImageMagick](https://imagemagick.org/index.php).

The toolbox was primarily developed for music research, with a particular focus on studying the motion of musicians and dancers. But it can be used for any type of motion-related analysis based on video recordings.

## Display the content of a video file

### mggrid

Create a grid of images from a video file by sampling frames at equal distribution throughout the video. Example:

    ./mggrid.sh dance.mp4

By default, the source frame size is used and a 3x3 grid is created: 

![3x3 grid](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_grid.jpg)

You can specify the height of each frame, the dimensions (columns x rows) and the output name like this: 

    ./mggrid.sh dance.mp4 300 5 3 dance_grid_5x3.jpg

This will result in a grid image where each frame is 300 pixels tall, and with 5 columns and 3 rows: 

![5x3 grid](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_grid_5x3.jpg)


### mgtiles

This function is similar to mggrid but based on creating an image from a set of images (instead of a video). This function can best be used together with [mgkeyframes](https://github.com/fourMs/MGT-terminal/wiki#mgkeyframes).

### mgkeyframes

This function extracts all the *keyframes* from a .mp4 file. Keyframes are used by the MPEG compression to save storage space. Each keyframe contains the whole image, while subsequent frames only store what changed after the keyframe. If the function is used on a video file that does not contain keyframes (such as a .avi file with MJPEG compression), it will export all the frames of the file. Example usage: 

    ./mgkeyframes dance.mp4

This will generate one .tiff file for each keyframe: 

![keyframe images](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_keyframes.png)

These files can be used for further processing by other functions.

### mgbackground
### mgforeground
### mgmasks

### mgvideogram

Create videograms (horizontal and vertical) from a video file by averaging over columns and rows respectively. Example: 

    ./mgvideogram.sh dance.mp4

This will create two image files, the horizontal videogram looks like this: 

![Horizontal videogram](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_horizontal.jpg)

### mgpixelarray

Will create a image consisting of an array of pixels based on the average colour of each frame in a video file. This makes most sense for long video recordings where there are scene changes. For short videos with similar colour, you will just get something like this: 

    ./mgpixelarray dance.mp4

![example of pixel array](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_640.png)

Yes, that is mainly a blue line, resulting from the average colour of the video being blue throughout the entire video. The function works better on longer videos with scene changes. For example, here is a pixel array image of [Bergensbanen](https://tv.nrk.no/program/prho63004009), a 7-hour TV production of the train ride between Oslo and Bergen. The end result looks like this (1920 pixels wide):

![Pixel array image (1920 pixels wide) of the 7-hour TV production Bergensbanen](https://www.arj.no/wp-content/2020/03/BergensBanen720p_mLogo_1920.png)

As you see, not much is changing, but that also represents the slowness of the train ride. 

### mgslitscan


## Motion and motion history 


### mgmotion

Create a motion video by performing a "frame differencing" of the video. This means to subtract subsequent frames, which leaves only information about the pixels that changed between the frames. Example: 

    ./mgmotion.sh dance.mp4

This will create a motion video. Here is a screenshot from such a video: 

![Screenshot of motion video](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_motion.png)


### mghistory

Create motion history video from a video file. Example: 

    ./mgkeyframes dance.mp4

This will generate a motion history video with a blurring over 10 frames: 

![Frame from a motion history video](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_history.png)

The number of frames to include in the history can be specified:

    ./mgkeyframes dance.mp4 30

This will blur over 30 frames. 


### mgflow



## Pre-processing

### mgresample

This is a useful function for long videos that you want to "speed up" before running other processes. Example:

    ./mgresample.sh dance.mp4 4

This will speed up the video 4 times, hence make later processing quicker.






## Special cases

### mgricohflatten

This function can be used to "flatten" Ricoh Theta 360-degree videos. These cameras contain two fisheye lenses, capturing two 180-degree videos next to each other. This results in video files like this: 

![Screenshot from a video recorded with a Ricoh Theta.](https://www.arj.no/wp-content/2020/03/Screenshot-from-R0012298.MP4-1024x576.png)

These files are not very useful to watch or work with, so we need to somehow “flatten” them into a more meaningful video file. It can be done in the Ricoh mobile phone app but may be easier to do on a computer. The FFmpeg developers are working on native support for various 360-degree video files. This is implemented in the filter [v360](https://ffmpeg.org/ffmpeg-filters.html#v360). Meanwhile, this blog post](https://github.com/96fps/ThetaS-video-remap) shows how to do the flattening based on two [PGM files](https://en.wikipedia.org/wiki/Netpbm_format#PGM_example) that contain information about how the video should be mapped:

    ./mgricohflatten.sh ricoh-file.mp4

The result is a flattened video file, as shown below:

![Screenshot from a “flattened” 360-degree video.](https://www.arj.no/wp-content/2020/03/Screenshot-from-remapped.mp4-1024x512.png)

Read more in this [blog post](https://www.arj.no/2020/03/15/360-flattening/).


## Audio features

### mgwaveform

Create a simple waveform from the audio of a video file. Example: 

    ./mgwaveform.sh dance.mp4

This will create a waveform display like this: 

![Waveform](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_waveform.png)

### mgspectrogram

Create a spectrogram from the audio of a video file. Example: 

    ./mgspectrogram.sh dance.mp4

This will create a 1920x1080 spectrogram using the standard settings of FFmpeg: 

![Spectrogram](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_spectrogram.png)

## Batch processing


### mgbatchcompress
### mgbatchrotate


## Other resources 

- Koch, M. (2020). [An Introduction to FFmpeg, Timelapse and Fulldome Video Production, Color Grading, Audio Processing, Panasonic LUMIX GH5S, Image Processing and Astronomy Software](http://www.astro-electronic.de/FFmpeg_Book.pdf). 

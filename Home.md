Welcome to the MGT-terminal wiki! Below we present each of the functions in this library. 


## mggrid

Create a grid of images from a video file. Example:

    ./mggrid.sh dance.mp4

This will create a 3x3 grid. 

![3x3 grid](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_grid.jpg)

You can specify the height of each image (300), the dimensions of the grid (5x3), and the output name like this: 

    ./mggrid.sh dance.mp4 300 5 3 dance_grid_5x3.jpg

![5x3 grid](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_grid_5x3.jpg)

## mgtiles


## mgpixelarray

Will create a image consisting of an array of pixels based on the average colour of each frame in a video file. This makes most sense for long video recordings where there are scene changes. For short videos with similar colour, you will just get something like this: 

    ./mgpixelarray dance.mp4

![example of pixel array](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_640.png)

But for a longer video recording, like this one: 




## mgkeyframes

Will extract all the *keyframes* from an MPEG-file. Works best with .mp4 files. If used on, for example, .avi, it will export all frames. Example: 

    ./mgkeyframes dance.mp4

## mgbackground
## mgforeground
## mgmasks


## Motion and motion history 


### mgmotion


### mghistory

Create motion history video from a video file. Example: 

    ./mgkeyframes dance.mp4


### mgflow



## mgresample

This is a useful function for long videos that you want to "speed up" before running other processes. Example:

    ./mgresample.sh dance.mp4 4

This will speed up the video 4 times, hence make later processing quicker.


## mgslitscan




## Special cases

### mgricohflatten



## Audio features

### mgwaveform

Create a simple waveform from a video file. Example: 

    ./mgwaveform.sh dance.mp4

![Waveform](https://github.com/fourMs/MGT-terminal/blob/master/documentation/figures/tutorial/dance_waveform.png)

## Batch processing


### mgbatchcompress
### mgbatchrotate


## Other resources 

- Koch, M. (2020). [An Introduction to FFmpeg, Timelapse and Fulldome Video Production, Color Grading, Audio Processing, Panasonic LUMIX GH5S, Image Processing and Astronomy Software](http://www.astro-electronic.de/FFmpeg_Book.pdf). 

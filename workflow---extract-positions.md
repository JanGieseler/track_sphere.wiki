### 1) Acquire a video
The first step is to take a video of the levitated particle
#### a) Fast Camera (M110 - Phantom)
- Open the acquisition software (PCC)
- Go to `Live` tab
- Define settings (mainly `Resolution` and `Sample Rate`)
- Hit `capture` and then `trigger` to acquire a video
- To save the video from the camera buffer to the hard drive go to the Play tab and click `save cine`
- protip:
  - don't select 16 bpp to save disk space
  - don't write xml header file, this can be huge for long videos
- convert raw `.cine` to `.avi` with `batch convert files`
- don't write xml header file, this can be huge for long videos

#### b) Slow Camera (with surface - tablet)
- Open the acquisition software (ueye - cockpit)
- protip: define settings to limit image to region of interest
- acquire video (file -> record video sequence)


### 2) Extract Metainfo
The second step is to retrieve the metainfo from the video file (e.g. time between frames)
#### a) Fast Camera (M110 - Phantom)
- get meta-info from raw `.cine` with `batch convert files`
  - select the `.cine` file, limit frames to a few, e.g one
  - select `xml header file`
  - export
- protip: change folder to not overwrite existing `.cine` file and then move `.xml` into folder with `.cine`  file
#### b) Slow Camera (with surface - tablet)
- extract `.json` file from `.avi` file with `mediainfo` program (https://mediaarena.net/MedioInfo)


### 3) Extract Position information
The third step is to obtain the x-y position of the particle from analysis of the video frames. This is now the same for both video sources. The only difference is that in one case the metainfo is in a `.xml` file and in the other in a `.json` file. However, the program is smart enough to take care of this.
- A collection of helper functions and scripts to extract the position information using the `opencv` library can be found here: https://github.com/JanGieseler/track_sphere and should be installed
- The folder `examples` contains some examples that extract the position from an example video that is part of the `track_sphere` package. Some might be outdated but in general run those as a quick test that everything is setup and installed properly
- the core of the code is in `track_sphere` in particular the function `extract_position_data` in `extract_data_opencv`
- the `scripts` folder contains scripts to extract positions, frequencies, Q-factors, etc. Probably the most relevant is `batch_extract_position.py`. The batch indicates that the script extracts particular data (e.g. position) from a collection of videos (i.e. a series of measurements).
- processed data is generally written to a folder called `processed_data`, the main idea being to extract a closed high level data set from the raw data (i.e. all the relevant information is written to `processed_data`). For instance when we extract the position, we also save images that show how the data is being processed and save a `.json` file that contains all the parameters used in the data_processing as well as meta-data from the video (e.g. frame rate). Thus, after running `extract_position_data()`, the `processed_data` contains a folder with the name of the video with a subfolder `position_data`. This folder has
- a subfolder `video-img` containing images of single frames that show how the algorithm works, where `video.avi` is the name of the video
- a file text file `video.dat` with the x-y positions for each frame
- a file `video.json` with the metadata

A log of our research, as part of the Digital Media Nomads project at [Scum Studios](https://www.scumstudios.be)

#### September 2023

***Workflow changes***
- Finalizing scripts due to discontinuation of Azure Kinect cameras
- Point clouds can now be depth clipped and filtered with single conversion script
- Tried to implement multiprocessing but kept getting incorrect matches between depth and color data

***Issues***
- Multithreading keeps giving problems during conversion
- Azure Kinect cameras have been discontinued
- Azure Kinect SDK won't receive any more updates, making it harder to use them in future versions of Linux

***Findings***
- We're able to make 4K 30fps recordings with our four cameras consistently
- Syncronization works well, even on longer (5 mins+) recordings
- While long recodrings are possible, even with all the filtering and optimizations  datasets are still quite large
- For a budget system this is still a great solution for offline applications, but the future is currently unclear with regards to the discontinuation of the cameras and software

***

#### August 2023

***Workflow changes***
- Switching focus to improve speed in some of the conversion operations
- Added fixed point number downsampling algorithm to conversion script
- Point cloud edge / nearest neighbour filtering added to conversion script, allowing for some automated parameter based cleanup
- Dropped direct conversion to Alembic target
- Dropped automatic alignment target

***Issues***
- Still need to work on optimizing all of the steps of the conversion process.
- Converting directly to alembic would add unnecessary complexity and not enough value
- Automatic alignment doesn't work due to lens distortion

***Findings***
- Data heavy workflow can be tedious to manage, but the results are quite promising
- One downside of the Kinect cameras is that they upscale their depth data to the recording resolution, leading to unwanted artifacts in certain situations
- While most surfaces can be recorded quite accurately, dark and / or relective fabrics are sometimes not recognized due to the infrared light not being reflected back to the sensor
- Capturing large volumes leads to inconsistencies in outer regions due to lens distortion

***

#### July 2023

***Workflow changes***
- Recording script finishing touches, all cameras are detected correctly every time, even on newer versions of Linux
- Conversion script is getting more robust, trying to use Open3D to align point clouds automatically for each frame
- Testing camera distances to find optimal resolutions for different shots / situations
- Initial implementation of downsampling, giving each frame the same amount of points

***Issues***
- Automatic alignment is proving to be quite a hurdle
- Point clouds suffer from distortion due to singular viewpoint and fixed conversion model

***Findings***
- Slowest part of the workflow is the manual alignment
- Rather than trying to solve alignment in software, it might be worth building a physical rig with fixed dimensions
- Converting to PLY can still be on the slow side, depending on the number of voxel operations per frame

***

#### June 2023

***Workflow changes***
- Continued work on the recording script to be able to select main and sub cameras more easily
- UI improvements to select quality and fixed recording length
- Ongoing research to convert video sequences to Alembic directly, or through a 3D application

***Issues***
- Not able to align the point clouds automatically yet
- Looking in to ways to compress of filter the output data, currently PLY files are raw uncompressed data
- No automatic pruning of unneccesary data yet

***Findings***
- Scripts are working well, data management is still something to think about
- Integration into realtime applications seems less likely to be possible due to data constraints

***

#### May 2023

***Workflow changes***
- Switching to Linux development environment for custom-built pipeline. (Linux Mint 20.3)
- Decoupled recording and point cloud generation, each step is now a separate process.
- Building on K4A Tools and Open3D to create a simple acquisition and point cloud conversion pipeline.
- Fine tuning the right combination of depth and video resolution for maximum coverage and resolution.
- Recording Automation is currently handled by a shell script that calls K4Arecorder sub processes, with sync functionality fully working.

***Issues***
- Finding the right libraries for processing took some experimentation, settled on Open3D currently.
- Currently still converting to PLY file sequences for each frame of video, would like to find a way to generate Alembic caches instead.
- Had some issues getting the k4arecorder to play well with Open3D, but it worked out in the end.

***Findings***
- Decoupling recording and processing seems like the right move.
- Amount of Kinects is now only limited by hardware, with the right PC it should be possible to easily record 10+ sensor streams.
- Tooling will focus on Linux moving forward, this also allows us to open source everything.
- So far, very stable base for a pipeline with no major issues at this stage of the process.
- Able to consistently record for a long time at highest resolution with all cameras without issues.

***


#### April 2023

***Workflow changes***
- Switched to optical fiber 15m USB cables.
- Conceptualized working with K4A Tools to record sensors streams separately.
- Wrote a shell to record multiple sensor streams to mkv files built on k4arecorder.

***Issues***
- Brekel Point Cloud can't record at maximum resolution and frame rate on all 4 cameras on the RTX 4080.
- Unfortunately still having issues with the software crashing frequently.

***Findings***
- First recordings with all 4 cameras at various low resolutions.
- Brekel Point Cloud is proving harder to work with than expected.
- Might be best to decouple recording and processing steps if possible.
- Recording the raw sensor streams at maximum resolution is easy to set up and gives more flexibility and is very stable.
- Initial tests on switching to Linux environment.

***

#### March 2023

***Workflow Changes***
- Added a [Startech PEXUSB3S44V](https://www.startech.com/en-us/cards-adapters/pexusb3s44v) dedicated USB card to workstation.
- Each USB port (and by extension each Kinect camera) now runs off of its own dedicated USB controller.

***Issues***
- Turns out the active 15m USB extenders have too much latency, as well terrible signal loss.
- Cameras aren't always detected properly.
- Brekel Point Cloud v3 is still in beta, hard to tell if the software is causing issues as well.

***Findings***
- Able to record with 3 cameras a few times with a lot of patience and fiddling about.

***


#### February 2023

***Initial Setup & Hardware Acquisition***
- 4x Azure Kinect cameras
- 4x 15m active USB cable extensions
- 4x 3.5mm Sync cables
- Workstation with RTX 4080, intended to run the [Brekel Point Cloud v3](https://brekel.com/brekel-pointcloud-v3/) software.

***Issues***
- Running 3+ cameras off the USB ports on the workstation motherboard tends to overload the USB controller and hard lock the software and in some cases the OS (Windows 11).
- Unable to run the desired full 4 camera setup.

***Findings***
- Even with all the issues, a first few recordings are created with 2 cameras.
# Volumetric Capture Research Timeline
A log of our research, as part of the Digital Media Nomads project at [Scum Studios](https://www.scumstudios.be)

##### May 2023

***Workflow changes***
- Switching to Linux development environment for custom-built pipeline. (Linux Mint 20.3)
- Decoupled recording and point cloud generation, each step is now a separate process.
- Building on K4A Tools and Open3D to create a simple acquisition and point cloud conversion pipeline.
- Fine tuning the right combination of depth and video resolution for maximum coverage and resolution.
- Recording Automation is currently handled by a shell script that calls K4Arecorder sub processes, with sync functionality fully working.

***Issues***
- Finding the right libraries for processing took some experimentation, settled on Open3D currently.
- Currently still converting to PLY file sequences for each frame of video, would like to find a way to generate Alembic caches instead.
- Had some issues getting the k4arecorder to play well with Open3d, but it worked out in the end.

***Findings***
- Decoupling recording and processing seems like the right move.
- Amount of Kinects is now only limited by hardware, with the right PC it should be possible to easily record 10+ sensor streams.
- Tooling will focus on Linux moving forward, this also allows us to open source everything.
- So far, very stable base for a pipeline with no major issues at this stage of the process.
- Able to consistently record for a long time at highest resolution with all cameras without issues.

***


##### April 2023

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

##### March 2023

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


### February 2023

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